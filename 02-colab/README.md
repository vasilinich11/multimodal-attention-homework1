# ДЗ 1 «Внимание своими руками»

Решение варианта 42. Оба ноутбука выполнены в Google Colab с T4, в каждом прошли 17 из 17 тестов. В `artifacts` сохранены результаты этого прогона.

- [dz1-attention.ipynb](dz1-attention.ipynb) - реализация внимания и блока трансформера.
- [dz1-bughunt.ipynb](dz1-bughunt.ipynb) - исправления, обучение и генерация текста.
- [REPORT.md](REPORT.md) - описание ошибок и результаты.

## Запуск в Colab

1. Загрузить первый ноутбук в [Colab](https://colab.research.google.com/) и выполнить все ячейки.
2. Загрузить второй ноутбук, выбрать T4 в меню «Среда выполнения → Сменить среду выполнения» и запустить все ячейки.
3. Проверить вывод `17 из 17`. Во втором ноутбуке после тестов начнётся обучение, затем появятся график и сгенерированный текст.
4. Сохранить ноутбуки с выводами. Файлы из `artifacts` можно скачать через панель файлов; для скачивания всей папки сначала собрать ZIP:

```python
import shutil
from google.colab import files

shutil.make_archive('artifacts_colab', 'zip', 'artifacts')
files.download('artifacts_colab.zip')
```

Данные создаются в ноутбуке, библиотеки в Colab уже установлены. Lock-файл там не нужен. При подключённом GPU перед обучением появится `Устройство: cuda`.

## Локальный запуск

Локально работа также проверена в Linux на CPU: Python 3.12.14, PyTorch 2.15.0+cpu. Результаты сохранены в [artifacts/cpu](artifacts/cpu/). Зависимости этого окружения зафиксированы в [requirements-lock.txt](requirements-lock.txt).

Для повторения нужен Python 3.12. Команды выполняются из папки с этим README:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-lock.txt
.venv/bin/python -m ipykernel install --prefix .venv --name python3 --display-name 'Python (attention)'
```

Открыть оба ноутбука в VS Code с расширением Jupyter, выбрать Python из `.venv` и выполнить ячейки сверху вниз. Выводы сохранить вместе с ноутбуками.

График - [loss.png](artifacts/loss.png), все потери - [loss_history.csv](artifacts/loss_history.csv), текст - [generated.txt](artifacts/generated.txt). Настройки и версии библиотек записаны в [metrics.json](artifacts/metrics.json), зависимости - в [requirements-lock.txt](requirements-lock.txt).
