# wasp-asp-fundamentals

Lecture-companion notebook for the WASP "Answer Set Programming for Planning" course (Section 3, Day 1 afternoon).

The notebook (`asp-fundamentals.ipynb`) is structured as three short hands-on segments that pair with Slides 4 (Facts and rules), 5 (Variables and grounding), and 6 (Choice rules) of the lecture deck. Each segment is a "predict, run, vary" exercise to reinforce the slide content.

This notebook runs *during* the lecture. The project notebook (`wasp-unsolvability-classifier.ipynb`, in a separate repo) runs during the project work block.

## Getting Started

You need:

- Python 3.10+
- `clingo` available on your `PATH`
  - Ubuntu/Debian: `apt install clingo`
  - macOS (Homebrew): `brew install clingo`
  - conda: `conda install -c potassco clingo`
- Jupyter Lab (or any other Jupyter frontend)

Recommended setup with [uv](https://github.com/astral-sh/uv):

```sh
uv venv --seed
source .venv/bin/activate
uv pip install jupyterlab
jupyter lab
```

Open `asp-fundamentals.ipynb` and run the first (setup) cell. It defines a small `run_clingo(...)` helper and runs a one-fact program as a smoke test. If that cell prints `hello` in an answer set, you're set.
