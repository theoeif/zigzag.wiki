## Description

Pre-commit is a GitHub Hook used to check code sanity before committing.  Our set up currently checks for trailing whitespace in all files or blank lines at the end of files. It also lints Python files with ruff and check security issues with `python-security`.

## Usage
`pre-commit` is a Python package that needs to be installed, for example via `pip` or `pipx`. (I recommend uv).
After installing pre-commit, the hook is installed in the directory as follows:
```bash
pre-commit install
```

You can then run a preliminary check with:
```bash
pre-commit run --all
```

If you want to commit without being blocked by pre-commit, you can skip the checks with:
```bash
git commit -m "my message" --no-verify
```