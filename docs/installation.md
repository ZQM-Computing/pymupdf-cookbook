# Installation and runtime prerequisites

## Supported Python environment

- Python 3.12 (the README's historical reference was Python 3.12.10).
- PyMuPDF 2.0, pinned in `requirements.txt`.
- No external PDF input is required; the four patterns generate synthetic documents.

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -c "import pymupdf; print(pymupdf.__version__)"
python examples/01-text-extract/run.py
python examples/02-page-ops/run.py
python examples/03-redaction/run.py
python examples/04-geo-reporting/run.py
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -c "import pymupdf; print(pymupdf.__version__)"
python examples/01-text-extract/run.py
python examples/02-page-ops/run.py
python examples/03-redaction/run.py
python examples/04-geo-reporting/run.py
```

Run each example in a disposable working directory or review its generated PDF outputs before cleanup. The patterns are design-only; these commands are documented execution steps, not evidence that the examples have been run in this audit.

## Licensing

PyMuPDF/MuPDF is dual-licensed under AGPL-3.0 or a commercial license. Review the upstream license and choose the appropriate license path before redistributing or embedding it in a proprietary product. The repository's MIT license does not replace the dependency's license obligations.

Official references: [PyMuPDF installation](https://pymupdf.readthedocs.io/en/latest/installation.html), [PyMuPDF 2.0 release](https://github.com/pymupdf/PyMuPDF/releases), and [PyPI package](https://pypi.org/project/pymupdf/2.0/).

**Status: exact package pin and install commands documented; no clean install or example execution performed in this audit.**
