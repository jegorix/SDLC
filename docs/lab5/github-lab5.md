# Публикация материалов ЛР №5 в GitHub

## Что включить в ветку

1. `docs/lab5/` — отдельный глоссарий, дополнительные спецификации, описания вариантов использования, исходники UML-диаграмм и изображения.
2. Изменение `sdd/investlab-sdd.md` с новыми проектными представлениями и трассируемостью.
3. `adr/0003-uml-dynamic-behavior.md` с обоснованием нотации и связей между моделями.
4. Файлы проекта `new_project/InvestLab`: `.gitignore`, `CMakeLists.txt`, `README.md`, `assets/`, `src/`, `tests/`. Каталоги сборки, старые материалы ЛР №3 и локальные данные не включать.
5. Отчёт ЛР №5 в `lab5/report/` или принятом в курсе каталоге отчётов.

Не добавлять ключи API, локальную базу SQLite, каталог сборки, кеши IDE или случайные файлы из `lab3/` и `new_project/`. В копии приложения включён `.gitignore` для сборки, локальных баз и секретов.

## Рекомендуемый порядок Git

Работать в новой ветке от `lab4/system-requirements`, чтобы история ЛР №4 осталась базой и изменения ЛР №5 были отдельно проверяемы.

```bash
git status
git branch --show-current
git log --oneline -5
git switch -c lab5/uml-dynamic-behavior lab4/system-requirements
```

После проверки списка изменённых файлов добавлять только конкретные пути. Не использовать `git add .`, поскольку в корне есть неотслеживаемые материалы прежних этапов.

```bash
git add sdd/investlab-sdd.md
git add adr/0003-uml-dynamic-behavior.md docs/lab5
# Если исходники приложения подготовлены к сдаче:
git add new_project/InvestLab/.gitignore
git add new_project/InvestLab/CMakeLists.txt
git add new_project/InvestLab/README.md
git add new_project/InvestLab/assets
git add new_project/InvestLab/src
git add new_project/InvestLab/tests
# Добавить финальный отчёт по принятой структуре проекта:
git add lab5/report

git status --short
git diff --cached --stat
git commit -m "lab5: model InvestLab dynamic behavior"
git push -u origin lab5/uml-dynamic-behavior
```

Если открывать Pull Request, базовой веткой должна быть `lab4/system-requirements`, а веткой сравнения — `lab5/uml-dynamic-behavior`. Сначала оставить PR в Draft и не сливать его без отдельного решения преподавателя. Перед сообщением преподавателю проверить, что в PR видны спецификации, SDD/ADR, все четыре диаграммы и отчёт.
