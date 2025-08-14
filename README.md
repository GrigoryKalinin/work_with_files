# Files Utils - Утилиты для работы с файлами

## Описание
Библиотека функций для удобной работы с различными форматами файлов: JSON, CSV, TXT и YAML.

## Функциональность
- **JSON файлы**: чтение, запись, добавление данных
- **CSV файлы**: чтение, запись, добавление строк
- **TXT файлы**: чтение, запись, добавление текста
- **YAML файлы**: чтение данных
- Поддержка различных кодировок
- Обработка ошибок

## Технологии
- **Python 3.x**
- **json** - работа с JSON
- **csv** - работа с CSV
- **yaml** - работа с YAML файлами

## Установка
```bash
pip install pyyaml
```

## Использование

### JSON файлы
```python
from files_utils import read_json, write_json, append_json

# Чтение JSON
data = read_json("data.json")

# Запись JSON
write_json({"key": "value"}, "output.json")

# Добавление в JSON
append_json({"new_key": "new_value"}, "data.json")
```

### CSV файлы
```python
from files_utils import read_csv, write_csv, append_csv

# Чтение CSV
data = read_csv("data.csv")

# Запись CSV
write_csv(["header1", "header2"], "output.csv")

# Добавление строки
append_csv(["value1", "value2"], "data.csv")
```

### TXT файлы
```python
from files_utils import read_txt, write_txt, append_txt

# Чтение текста
content = read_txt("file.txt")

# Запись текста
write_txt("Hello World", "output.txt")

# Добавление текста
append_txt("New line", "file.txt")
```

### YAML файлы
```python
from files_utils import read_yaml

# Чтение YAML
data = read_yaml("config.yaml")
```

## Структура проекта
```
hw_24/
├── files_utils.py         # Основная библиотека
├── files_utils_tests.py   # Тесты
├── test_csv.csv          # Тестовый CSV файл
├── test_txt.txt          # Тестовый TXT файл
├── test_yaml.yaml        # Тестовый YAML файл
├── test.json             # Тестовый JSON файл
└── README.md             # Документация
```

## Особенности
- **Кодировка**: По умолчанию UTF-8, настраивается для каждой функции
- **CSV разделитель**: По умолчанию точка с запятой (;)
- **Обработка ошибок**: Функции корректно обрабатывают исключения
- **Автоматическое форматирование**: JSON файлы сохраняются с отступами

## Тестирование
Запустите тесты для проверки функциональности:
```bash
python files_utils_tests.py
```

## Возможные улучшения
- Добавление поддержки XML файлов
- Реализация резервного копирования
- Добавление валидации данных
- Поддержка сжатых файлов
- Асинхронные операции с файлами

## Автор
Выполнено в рамках курса "Создание WEB-приложений с использованием Python"