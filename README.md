# alana-burrisanm-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m alana_burrisanm_kit.cli --help
```

```python
from alana_burrisanm_kit.core import AlanaBurrisanmTool

tool = AlanaBurrisanmTool()
print(tool)
```

## Layout

```
alana_burrisanm_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 alana-burrisanm
