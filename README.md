# 💼 Salary Analysis (HR Analytics, Pandas)

Мини‑проект по анализу зарплат сотрудников с помощью Python + Pandas.  
Показывает базовые приёмы HR‑аналитики: агрегации, группировки, сортировки, флаг «выше средней по компании».

---

## 🔹 Данные
Таблица `employees.csv` со столбцами:
- `name` — имя сотрудника
- `department` — отдел (IT, HR, Finance, Marketing, Sales)
- `salary` — зарплата
- `age` — возраст

---

## 🔹 Цели проекта
1. Средняя зарплата по компании.
2. Группировка по отделам: *count, mean, median, max salary, mean age*.
3. Сортировка отделов по средней зарплате (убывание).
4. Признак `above_company_avg` — True/False, зарплата выше средней по компании.
5. (Опционально) Визуализации.

---

## 🔧 Технологии
- Python 3
- Pandas
- Jupyter Notebook / Google Colab

---

## 🚀 Быстрый старт
```bash
pip install pandas
jupyter notebook salary_analysis.ipynb
```

---

## 📊 Ключевые шаги (фрагменты)
```python
import pandas as pd

df = pd.read_csv('employees.csv')

company_avg = df['salary'].mean()

dept_agg = (df.groupby('department')
              .agg(count=('name','size'),
                   mean_salary=('salary','mean'),
                   median_salary=('salary','median'),
                   max_salary=('salary','max'),
                   mean_age=('age','mean'))
              .sort_values('mean_salary', ascending=False)
              .round(2))

df['above_company_avg'] = df['salary'] > company_avg
```

---

## 🔚 Вывод
Проект демонстрирует базовые навыки HR‑аналитики в Pandas: агрегирование и сравнение отделов, признаки относительно общей средней, и подготовку понятных отчётов.
