# Python

## Функции и документация

- Указывать типы параметров.
- В docstring кратко описывать назначение функции, аргументы в разделе `Args` и результат в `Returns`. Примеры есть в [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings).
- Использовать тройные двойные кавычки `"""` для docstrings и многострочных строковых констант.
- Удалять закомментированный код. Если нужны оба варианта поведения, выбирать вариант через параметр и условие.

## Логирование

Записывать в лог ключевые этапы выполнения. Передавать строку формата и аргументы отдельно, чтобы логгер мог отложить форматирование.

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
