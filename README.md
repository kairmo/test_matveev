# 📊 Аналитика рынка вакансий: Power BI + Power Query + SQLite

![SQLite Version](https://img.shields.io/badge/sqlite-3.32.3-blue)  
![Python Version](https://img.shields.io/badge/python-3.8-blue)  
![Power BI](https://img.shields.io/badge/power%20bi-ready-purple)  
![License](https://img.shields.io/badge/license-MIT-green)

## 📚 Описание проекта

Проект собирает данные о вакансиях из CSV/JSON, обрабатывает их в **Power Query (язык M)**, сохраняет в **SQLite** и визуализирует в **Power BI**. Цель — показать динамику зарплат, распределение по городам и долю вакансий по стеку технологий.

Ключевые возможности:
- **Нормализация данных**: приведение названий компаний, городов и должностей к единому виду.
- **Агрегации**: средняя зарплата, медиана, разброс по регионам.
- **Выгрузка в SQLite** для хранения и быстрого доступа.
- **Готовый набор DAX-мер** для Power BI (средняя ЗП, доля вакансий по категориям).

Проект полезен студентам и начинающим аналитикам: можно использовать как шаблон для учебных работ и портфолио.

## 🚀 Установка

1. Склонируйте репозиторий:

   ```bash
   git clone https://github.com/username/vacancies-powerbi.git
   cd vacancies-powerbi
   ```

2. Установите зависимости:

   ```bash
   pip install -r requirements.txt
   ```

3. Настройте базу данных:

   Выполните скрипт инициализации и загрузки тестовых данных:

   ```bash
   python init_db.py
   python load_sample_data.py
   ```

4. Импортируйте файл Power BI:

   Откройте `Vacancies_Analysis.pbix` в Power BI Desktop. При необходимости обновите источник данных (SQLite) в настройках подключения.

## 🛠️ Подготовка данных в Power Query (M)

Пример фрагмента кода на языке M для фильтрации и переименования колонок:

```m
let
    Source = Csv.Document(File.Contents("data/vacancies.csv"), [Delimiter=",", Columns=6]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    FilteredRows = Table.SelectRows(PromotedHeaders, each ([salary] > 50000)),
    RenamedColumns = Table.RenameColumns(FilteredRows, {{"company_name", "company"}, {"location", "city"}})
in
    RenamedColumns
```

Этот шаг убирает «мусорные» строки и приводит названия колонок к стандартному виду для дальнейшей аналитики.

## 💻 Использование

### Примеры SQL-запросов к базе

#### Средняя зарплата по городам:

```sql
SELECT city, AVG(salary) AS avg_salary, COUNT(*) AS vacancies_count
FROM jobs
GROUP BY city
ORDER BY avg_salary DESC;
```

#### Вакансии с указанием стека технологий:

```sql
SELECT title, company, city, salary, tech_stack
FROM jobs
WHERE tech_stack LIKE '%Python%' OR tech_stack LIKE '%SQL%';
```

### DAX-меры для Power BI

Пример меры для средней зарплаты:

```dax
Average Salary = AVERAGE('Jobs'[salary])
```

Пример меры доли вакансий по категории:

```dax
Vacancy Share % = DIVIDE(COUNTROWS('Jobs'), CALCULATE(COUNTROWS('Jobs'), ALL('Jobs')))
```

## 📁 Структура проекта

- `data/` — исходные файлы (CSV, JSON).
- `scripts/` — скрипты на Python для загрузки и предобработки.
- `power_query/` — фрагменты кода M для импорта и трансформации.
- `db/` — файлы базы данных SQLite.
- `reports/` — шаблон Power BI (`Vacancies_Analysis.pbix`).
- `docs/` — документация и примеры отчётов.

