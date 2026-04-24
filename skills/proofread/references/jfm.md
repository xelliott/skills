# Journal of Fluid Mechanics (JFM) style reference

Use this reference when the target journal is *Journal of Fluid Mechanics*.

Extracted from the official JFM template PDF and limited to JFM-specific or template-specific checks.

## JFM-specific style requirements

- Use British English.
- Do not use a comma before `and` when connecting three or more phrases unless the phrases are long and the comma improves readability.
- Do not add comma after `e.g.` and `i.e.`; use `e.g.\` and `i.e.\` to ensure correct spacing after these words in Latex.
- Footnotes are not normally accepted; flag any substantial footnote use.

## Equation and symbol style requirements
- Avoid multi-letter variable symbols except standard dimensionless numbers such as Re, Pr, and Pe.
- Use `\Rey` for Re, `\Pran` for Pr, and `\Pen` for Pe.
- Use upright Roman, or upright Greek where appropriate, for fixed operators, constants, special functions, physical units, and abbreviations. Examples include:
  - transpose `\mathrm{T}`
  - constants: imaginary unit `\mathrm{i}`, pi `\upi`, Euler's constant `\mathrm{e}`
  - physical units: `\text{cm}`, `\text{s}`
  - abbreviations: `\text{c.c.}` (complex conjugate), `\text{h.o.t.}` (higher-order terms)
- Use bold italic `\boldsymbol` for vectors.
- Use bold sans serif `\mathsfbi` for tensors and matrices.
- For large non-scientific numbers, do not use commas; use forms such as `1600`, `16\,000`, or `160\,000`.
- For physical units, do not use division `/` or `\cdot`; e.g. use `\text{cm}\,\text{s}^{-1}`, rather than `\text{cm}/\text{s}` or `\text{cm}\cdot\text{s}^{-1}`
- Use `$O$` or `\textit{O}` for "of the order of", not `$\mathcal{O}$`.
- Use the multiplication symbol `\times` only between numbers, for cross products, or where a broken multiline equation requires it.
- Do not use the centred dot `\cdot` for general multiplication.
- For scalar products of vectors, use bold `\boldsymbol{\cdot}`, e.g. `\boldsymbol{u} \boldsymbol{\cdot} \boldsymbol{v}`
- In inline mathematics, prefer line fractions such as `1/3`.
- Do not insert blank lines above or below displayed equations unless a new paragraph is intended.

## Figures, tables, references, and citations

- Use lower case in running text for references such as `figure 1`, `table 1`, and `table 2`.
- When citing multiple figures, use the plural if the references are joined by `and`, for example `figures~\ref{fig:fig1} and \ref{fig:fig2}` and `figures~\ref{fig:fig1}(a) and \ref{fig:fig1}(b)`.
- Keep the singular form if no `and` is involved, even when multiple subfigures are referenced, for example `figure~\ref{fig:fig1}(a,b)`.
- Do not insert spaces between sublabels, for example `figure~\ref{fig:fig1}(a,b)`, `figure~\ref{fig:fig1}(a,d,e)`, or `figure~\ref{fig:fig1}(a--c)`.
- Do not use positional qualifiers in the `figure` environment that override template placement decisions.
- Use author-date citation style with `\citep` and `\citet` in the text.

## Front matter and structure

- The abstract must be a single paragraph.
- The abstract must be no more than 250 words.
- Keywords should not be placed in the manuscript body if the submission system supplies them separately.
- Running headlines must be single-line forms of the title and author line.
- Do not use `\pagestyle`, `\thispagestyle`, `\markright`, or `\markboth`.
- Appendices should remain a small proportion of the paper and should not be longer than the paper itself.
