# Obsidian LaTeX References

`obsidian-latex-references` connects Obsidian's open-source LaTeX Live editor to mathematical callouts in your vault and publishes approved references to Digital Garden. You get live editing, standard undo and redo, LaTeX Suite snippet expansion, PDF compilation with SyncTeX, and an `Option+L` picker that inserts clickable links into compiled homework PDFs.

---

## Architectural model

```
┌─────────────────────────────────────────────────────────────┐
│ Obsidian Desktop Environment                                │
│                                                             │
│  ┌───────────────────────┐       ┌───────────────────────┐  │
│  │      LaTeX Live       │       │ obsidian-latex-ref    │  │
│  │  (Editor & Compiler)  │       │ (Reference Extension) │  │
│  │                       │       │                       │  │
│  │ • .tex & .sty editing │<──────│ • Option+L Picker     │  │
│  │ • Cmd+Z Undo / Redo   │  via  │ • Vault Math Callouts │  │
│  │ • LaTeX Suite Snippet │  API  │ • Stable Identities   │  │
│  │ • PDF Canvas Preview  │       │ • Snapshot Approvals  │  │
│  │ • SyncTeX navigation  │       │ • gardenrefs.tex Sync │  │
│  └───────────┬───────────┘       └───────────┬───────────┘  │
│              │                               │              │
└──────────────┼───────────────────────────────┼──────────────┘
               ▼                               ▼
       ┌───────────────┐               ┌───────────────┐
       │ Homework PDF  │               │Digital Garden │
       │ (with links)  │               │ (/latex-ref/) │
       └───────────────┘               └───────────────┘
```

1. **LaTeX Live handles editing, snippets, and PDF compilation.**
   - It runs a CodeMirror 6 editor with standard macOS shortcuts, including `Cmd+Z`, `Cmd+Shift+Z`, `Cmd+S`, and `Cmd+Enter`.
   - It integrates with `obsidian-latex-suite` for snippet expansion.
   - It supports both plain source mode and live rendered math mode.
   - It renders a side-by-side canvas PDF preview with forward and reverse SyncTeX navigation.
   - It keeps the last successful PDF on screen when a build hits a syntax error.

2. **LaTeX References manages mathematical callout links.**
   - It connects through LaTeX Live's `registerTexEditorExtension` API.
   - Pressing `Option+L`, shown as `⌥ L`, opens a searchable mathematical reference picker.
   - The picker searches definitions, theorems, lemmas, and formulas across course notes.
   - Picking an item inserts `\gardenref{stable-id}{selected text}`.
   - Each reference follows a 5-state publication lifecycle from `Draft` to `Approved Locally`, then `Awaiting Deploy`, and finally `Published` or `Deploy Failed`.

3. **Digital Garden publishes approved references.**
   - Approved references deploy to `https://obsidian.koltensserver.com/latex-references/<id>/`.
   - Published references stay unlisted and excluded from site navigation, search results, and graph view.
   - Clickable links in compiled homework PDFs open the published reference snapshot.

4. **The `gardenref.sty` package compiles outside Obsidian and on Overleaf.**
   - Install it globally at `~/Library/texmf/tex/latex/gardenref/gardenref.sty`.
   - Documents compile without Obsidian using command-line `latexmk`, Overleaf, or continuous integration.
   - The package resolves live references from the local `gardenrefs.tex` file.
   - Putting `\IfFileExists{gardenref.sty}{\usepackage{gardenref}}{}` and `\providecommand{\gardenref}[2]{#2}` in a shared preamble falls back to plain text and math when `gardenref.sty` and `gardenrefs.tex` are absent.

---

## The reference workflow

1. Open a `.tex` homework file, such as `MATH4281_HW8.tex`.
2. Highlight a mathematical term, such as `homomorphism`, and press `Option+L`, shown as `⌥ L`, to search and insert `\gardenref{def-group-homomorphism}{homomorphism}`.
3. Click any `\gardenref{id}{display-text}` command in the editor to open the Manage Reference Snapshot modal. From there you can re-verify live status, push updates, or click Remove Link to revert that occurrence back to plain text with `Cmd+Z` undo support.
4. Save or compile with `Cmd+S` or `Cmd+Enter`:
   - Verified references render as clickable hyperlinks to `https://obsidian.koltensserver.com/latex-references/<id>/`.
   - On Overleaf or any setup without `gardenref.sty`, `\gardenref` renders as plain text and math without errors or warnings.

---

## Repository structure

```
obsidian-latex-references/
├── obsidian-plugin/      # Lightweight Obsidian reference extension (26KB bundle)
├── reference-core/       # Pure TypeScript indexing, identity resolution & manifest logic
├── latex/                # gardenref.sty standalone LaTeX package & tests
├── garden-plugin/        # Digital Garden Eleventy templates & data handlers
├── tests/                # Full test suites (e2e, isolation, homework compatibility)
└── docs/                 # Architecture & verification records
```

---

## Verification and testing

Run all test suites across the project:

```bash
npm test
```

Individual suites can be run directly:

- Run `node --test reference-core/tests/*.test.cjs` for the reference core tests.
- Run `./latex/tests/run_tests.sh` to verify the LaTeX package.
- Run `node --test tests/e2e_prototype.test.cjs` for the end-to-end prototype suite.
- Run `node --test tests/isolation_verification.test.cjs` for architectural isolation checks.
- Run `node --test tests/homework_compatibility.test.cjs` to test all 9 homework documents, covering HW1 through HW8 and `EXAM1_Review`.

---

## License

[MIT](LICENSE) © 2026 koltensaccount
