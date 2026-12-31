# prairienightowl-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m prairienightowl_kit.cli --help
```

```python
from prairienightowl_kit.core import PrairienightowlTool

tool = PrairienightowlTool()
print(tool)
```

## Layout

```
prairienightowl_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 prairienightowl
