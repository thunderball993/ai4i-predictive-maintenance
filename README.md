# Выявление отказного состояния оборудования по технологическим параметрам

Учебный проект по анализу данных и машинному обучению на открытом наборе данных **UCI AI4I 2020 Predictive Maintenance Dataset**.

## Цель и практический смысл
- **Задача:** бинарная классификация состояния оборудования (`Machine failure`: `0` - норма, `1` - отказ) по текущим технологическим параметрам.
- **Пользователь:** инженер по ТОиР / оператор производственной линии.
- **Поддерживаемое решение:** своевременная проверка или остановка оборудования при повышенном риске отказа.

## Данные
- **Источник:** [UCI Machine Learning Repository - AI4I 2020](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- **Объем:** 10 000 наблюдений, 14 столбцов (в качестве входных признаков используются 6 параметров: `Type`, `Air temperature [K]`, `Process temperature [K]`, `Rotational speed [rpm]`, `Torque [Nm]`, `Tool wear [min]`).
- При первом запуске ноутбук автоматически скачивает архив с UCI и распаковывает `ai4i2020.csv`.

## Установка и запуск
```bash
python -m venv .venv
source .venv/bin/activate  # для Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook project.ipynb
```

В открывшемся блокноте выполните **Run -> Run All Cells**. После выполнения в папке появятся:
- `model_bundle.joblib` - сохраненный `Pipeline` (предобработка + модель);
- `class_balance.png`, `features_by_failure.png`, `correlation_heatmap.png`, `confusion_matrix.png` - графики для отчета и презентации.
