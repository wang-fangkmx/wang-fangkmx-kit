# wang-fangkmx-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wang_fangkmx_kit.cli --help
```

```python
from wang_fangkmx_kit.core import WangFangkmxTool

tool = WangFangkmxTool()
print(tool)
```

## Layout

```
wang_fangkmx_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wang-fangkmx
