# Twin Primes Moonshot

Status: public archive of papers and machine-checked Lean 4 formalizations from the Dead Math Society research conference on the Twin Prime and Binary Goldbach conjectures.

## Repository layout

- `papers/`: conference manuscripts in LuaLaTeX (`main.tex`) alongside compiled PDFs (`main.pdf`).
- `lean/`: unified `ConferenceNotes` Lean 4 library targeting `leanprover/lean4:v4.34.1` and Mathlib `v4.34.1`.
- `templates/dead-math-paper/`: Dead Math Society LuaLaTeX document class and cellular-automata Lua rendering modules.

## Building papers

Each paper compiles with LuaLaTeX using the bundled `templates/dead-math-paper/` class:

```sh
cd papers/01-f3t-reflected-twin-primes
TEXINPUTS="../../templates/dead-math-paper//:" lualatex main.tex
TEXINPUTS="../../templates/dead-math-paper//:" lualatex main.tex
```

## Verifying Lean 4 proofs

From `lean/`:

```sh
lake exe cache get
lake build
```
