# spencer-gracebf-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m spencer_gracebf_kit.cli --help
```

```python
from spencer_gracebf_kit.core import SpencerGracebfTool

tool = SpencerGracebfTool()
print(tool)
```

## Layout

```
spencer_gracebf_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 spencer-gracebf
