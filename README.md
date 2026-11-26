# Rella paper

**Working title:** Do Tabular Foundation Models Need Model-Specific Relational Feature Search?

English ICML-style outline and first introduction draft for an empirical study of relational feature transfer between tree models and TFMs.

## Files

- [OUTLINE.md](OUTLINE.md): storyline, section plan, A–H evidence map, visuals, and claim boundaries.
- [sections/introduction.tex](sections/introduction.tex): introduction draft.
- [sections/study.tex](sections/study.tex): section skeleton, estimands, and result slots.
- [main.tex](main.tex): manuscript entry point using the included ICML 2027 style.
- [references.bib](references.bib): initial checked references, to be expanded.

Imported template/style files remain intact. The existing example_paper.pdf is the template, not a compiled version of this draft.

## Overleaf and compilation

After GitHub synchronization, select **main.tex** as the Overleaf main document.

With a local TeX installation:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Alternatively run pdflatex, bibtex, then pdflatex twice. Compilation and visual layout have not been checked in this revision; static checks cover brace/environment balance, input paths, and citation-key resolution.

## Scope

This is an outline-first draft, not submission-ready text. The planned final paper includes completed A–F, with **E required but currently unfilled**. G/H are optional. F has a published summary; detailed artifacts require verification.

Draft notes are intentionally visible. Finalize claims only after E; complete related work, evidence audit, anonymization, and the actual AI-use/verification disclosure before submission.
