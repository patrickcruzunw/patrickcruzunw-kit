# patrickcruzunw-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m patrickcruzunw_kit.cli --help
```

```python
from patrickcruzunw_kit.core import PatrickcruzunwTool

tool = PatrickcruzunwTool()
print(tool)
```

## Layout

```
patrickcruzunw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 patrickcruzunw
