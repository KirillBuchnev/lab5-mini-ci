# Мини-репозиторий для показа CI

В репозитории намеренно два теста:

- `tests/test_ok.py` — рабочий, проходит;
- `tests/test_intentionally_failing.py` — падающий, нужен, чтобы показать, как CI краснеет.

Ожидаемый результат `python -m pytest -v`: `1 passed, 1 failed`.

## Локальный запуск

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest -v
```

## Как выложить на GitHub и увидеть красный пайплайн

```bash
cd "путь/к/lab5_mini_ci"
git init -b main
git add .
git commit -m "CI demo: one passing and one failing test"
git remote add origin git@github.com:ВАШ_ЛОГИН/ИМЯ_РЕПО.git
git push -u origin main
```

После пуша: вкладка **Actions** → workflow **CI** → джоба **test** закончится красным,
в логе будет `1 failed, 1 passed`.

## Как показать зелёный пайплайн

Удалить или исправить падающий тест:

```bash
git rm tests/test_intentionally_failing.py
git commit -m "Remove intentionally failing test"
git push
```

Второй запуск CI станет зелёным: `1 passed`.
