# AGENTS.md

## Generated notebooks

- The `en/` and `zh/` directories are generated from `dnnl-notes`. Make lasting notebook content changes in the corresponding upstream `.qmd` file.
- `.github/workflows/sync-from-dnnl.yml` replaces the target language directory and then runs `utils/ipynb_generate_toc.py`. Edit the workflow or utility here when the task concerns synchronization or table-of-contents generation. See `CONTRIBUTING.md` for where to submit contributions.

## Python environment

- Run commands from this repository root. The project uses the Python pin in `.python-version` and a local `dnnlpy` submodule. If the submodule checkout is missing, run `git submodule update --init dnnlpy` before syncing dependencies.
- Reuse the existing `.venv` if it has the required tools. If it is missing or needs dependencies, run `uv sync --locked --extra dev`. Once it is ready, use `uv run --no-sync` for Python tools and Jupyter. Update `uv.lock` when the task changes dependencies.

## Formatting and checks

- Format changed Python utilities with `uv run --no-sync ruff format <paths>` and lint them with `uv run --no-sync ruff check <paths>`. Keep formatting scoped to the files you edited.
- If the task explicitly requires a direct notebook edit, format its code cells with `uv run --no-sync ruff format <notebook.ipynb>`. Inspect the notebook diff for unrelated cell, metadata, or output changes.
- For changes to table-of-contents generation, exercise the utility on sample content and check the links it emits. Use the workflow for the argument list.
- If you need to read a PDF, use `pdftotext`.
