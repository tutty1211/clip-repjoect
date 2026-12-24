cd ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/
git clone https://github.com/lauracraft/clip_reproject.git
clip_reproject/
├── __init__.py                       # Точка входа QGIS
├── clip_reproject.py                 # Подключение, запуск, сообщения
├── clip_reproject_dialog.py          # Управление диалогом и валидация формы
├── clip_reproject_dialog_base.ui     # Форма Qt Designer
├── processor.py                     # Параметры и геообработка
├── validation.py                    # Проверки входных данных
├── metadata.txt                     # Метаданные плагина
├── icon.png                         # Значок
├── tests/                           # Модульные тесты и моки
├── scripts/build_zip.py             # Сборка установочного архива
├── .github/workflows/main.yaml      # Ruff → pytest → ZIP
├── requirements-dev.txt             # Зависимости разработки
├── pyproject.toml                   # Настройки линтера, тестов и покрытия
├── docs/interface.png               # Скриншот
├── LICENSE                          # Текст GPL версии 2
└── README.md                        # Руководство пользователя
python -m pip install -r requirements-dev.txt
ruff check .
ruff format --check .
python -m pytest --cov --cov-report=term-missing --cov-report=html --cov-fail-under=70
python scripts/build_zip.py
