# GPRC paper, LaTeX package v0.2 (2026-09-14)

Geopolitical Risk and Corporate Bond Credit Ratings: Why Do Green Bonds Adjust Faster?
Colak, Janda, Zhang.

## Root documents (set in Overleaf: Menu > Main document)

| File | Output | Pages |
|---|---|---|
| `main.tex` | paper (title, abstract, Sections 1 to 8, references, Appendix A) | 69 |
| `online_appendix.tex` | Online Appendix (memo appendix tables/figures + WSE matching design) | 22 |

Compiler: pdfLaTeX. Bibliography: BibTeX, style `apalike`, file `references.bib` (shared by both documents).
Both documents compile locally with zero LaTeX and BibTeX warnings (MiKTeX, three pdflatex passes + bibtex).

## Layout

```
main.tex
online_appendix.tex          generated from the results-memo appendix (do not edit by hand upstream)
references.bib               working bibliography (Overleaf export + 15 user-approved additions, metadata notes removed)
sections/01_introduction.tex ... 08_conclusion.tex
appendix/A_proofs.tex        Appendix A (proofs, model), input by main.tex
appendix/online_appendix_A_wse.tex   WSE matching design, input by online_appendix.tex
tables/tab_*.tex             regression tables, verbatim from the results memo
figures/user/                the authors' figures (Data Section, GRPC)
figures/memo/                figures from the results memo
figures/model/               fig_model_paths.pdf (Section 3 illustration)
```

## Notes

- `% TODO` comments inside the section files mark items still awaiting data or a decision
  (lincom SE of beta1+beta3, winsorisation of the interest-coverage indicator, Fan 2026 reference).
- Number source tables and citation tables sit as comments at the end of each section file.
