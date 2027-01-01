# Python

## Functions and documentation

- Add type hints to function parameters.
- Start each docstring with a brief summary of what the function does. Describe the arguments under `Args` and the return value under `Returns`. See the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for examples.
- Use triple double quotes (`"""`) for docstrings and multiline string constants.
- Remove commented-out code. If you need both behaviors, use a parameter and a conditional to choose between them.

## Logging

Log key steps as the program runs. Pass the format string and its arguments separately so the logger can defer formatting.

```python
import logging

logger = logging.getLogger(__name__)


def count_labels(labels: list[str]) -> int:
    """Count distinct labels in a dataset.

    Args:
        labels: One label per sample.

    Returns:
        The number of distinct labels.
    """
    count = len(set(labels))
    logger.info("Found %d distinct labels in %d samples", count, len(labels))
    return count
```
