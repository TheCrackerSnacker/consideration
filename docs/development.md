# Development checks

The project requires Python 3.11 or newer. Runtime dependencies are empty;
Ruff is listed in the development dependency group in `pyproject.toml`.

Run the complete unit suite from the repository root:

```text
python -m unittest discover -s tests -t .
```

Run Ruff's lint and formatting checks:

```text
ruff check .
ruff format --check .
```

`ruff format --check .` only checks formatting. To apply formatting fixes, run:

```text
ruff format .
```

Then rerun the test suite and checks. Before submitting changes, also compile
the source/test trees and check the diff for whitespace errors:

```text
python -m compileall -q consideration plugins tests
git diff --check
```

For configuration validation, set `OPENAI_BASE_URL` and run
`python -m consideration --config examples/config.yaml --check`. The example
plugin manifests and their launched sources are verified during startup; use
the same artifacts and config when replaying body-enabled journals.
