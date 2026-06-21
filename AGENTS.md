# Agent Notes

Keep the repo organized by purpose.

@docs/proposal/mihajlo_madic_2119_predlog_projekta.pdf

## Structure

```text
.
├── docs/
│   ├── lectures/
│   ├── papers/
│   ├── proposal/
│   └── report/
├── research/
│   ├── notebooks/
│   ├── notes/
│   └── prototypes/
└── impl/
    ├── configs/
    ├── scripts/
    ├── src/
    └── tests/
```

## Rules

- `docs/` is for the proposal, final report, papers, lectures, and project documentation.
  - `docs/proposal/` contains the project application/proposal LaTeX source, bibliography, and submitted PDF.
- `research/` is for notebooks, exploratory experiments, notes, and learning writeups.
- `impl/` is for the actual runnable project implementation.
- Do not mix exploratory notebooks into `impl/`.
- Do not edit lecture PDFs in `docs/lectures/`.
- Ask before changing proposal/report prose unless the user explicitly asks to apply edits.
- Preserve Serbian Latin text and existing `\mvp{}` / `\str{}` markings in LaTeX documents.
- When touching references, cross-check that every `\cite{...}` key exists in the active `.bib` file and that links are semantically relevant.

## Build LaTeX Documents

From the directory containing the target `.tex` file:

```sh
pdflatex -interaction=nonstopmode -halt-on-error <main>.tex
bibtex <main>
pdflatex -interaction=nonstopmode -halt-on-error <main>.tex
pdflatex -interaction=nonstopmode -halt-on-error <main>.tex
```

Replace `<main>` with the main LaTeX filename without the `.tex` extension for the BibTeX step. Keep generated auxiliary files out of version control unless the user explicitly wants them.
