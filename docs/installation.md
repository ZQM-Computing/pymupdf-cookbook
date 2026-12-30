# Installation and runtime prerequisites

## Important version qualification

The README records a historical fleet label of “PyMuPDF 2.0” in a Python 3.12.10 environment, but does not provide a package lock or a verifiable upstream release identifier for that label. Do not blindly run `pip install PyMuPDF==2.0` or assume it is a valid package version. First inspect the actual installed distribution metadata and identify the intended exact release.

## Isolated environment

Use Python 3.12 and create a project-local virtual environment:

Linux/macOS:
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Windows PowerShell:
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

After resolving the intended PyMuPDF version against the official [PyMuPDF installation documentation](https://pymupdf.readthedocs.io/en/latest/installation.html), pin that verified version in a requirements file and install it. The cookbook examples are design-only; no example execution or rendering result is validated.

Use `import pymupdf` as the README directs; avoid deprecated `fitz` imports. Generated PDFs should be synthetic and written to a disposable output directory. Redaction examples require separate verification that removed content is not recoverable from the saved PDF.

**Status: Python environment path documented; PyMuPDF version ambiguity is an explicit blocker; examples remain unverified.**
