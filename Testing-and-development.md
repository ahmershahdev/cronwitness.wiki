# Testing and development

Work in a branch and run the lockfile-backed test commands before opening a pull request.

```sh
uv sync --locked --no-build
uv run ruff check
uv run ruff format --check
uv run mypy
uv run pytest
npm --prefix headlamp ci --ignore-scripts
npm --prefix headlamp run typecheck
npm --prefix headlamp test
npm --prefix headlamp run build
```

CI checks the store against TimescaleDB and the Kubernetes operator and Headlamp journeys on kind.
Use fixtures with synthetic data when developing and testing.

[Contributing](https://github.com/ahmershahdev/cronwitness/blob/main/CONTRIBUTING.md) ·
[Private security reporting](https://github.com/ahmershahdev/cronwitness/security/policy)
