# Нейронные сети и машинное обучение

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-0A66C2)

Учебные Jupyter Notebook с практическими заданиями по машинному обучению и нейронным сетям.

## Что находится в репозитории

| Notebook | Содержание | Запуск |
|---|---|---|
| [`01-linear-regression-simple-nn.ipynb`](./01-linear-regression-simple-nn.ipynb) | Линейная регрессия и простая нейронная сеть | [Открыть в Colab](https://colab.research.google.com/github/AndrMiAl/ml-neural-networks-labs/blob/main/01-linear-regression-simple-nn.ipynb) |
| [`02-seminar-03.ipynb`](./02-seminar-03.ipynb) | Выполненное задание третьего семинара | [Открыть в Colab](https://colab.research.google.com/github/AndrMiAl/ml-neural-networks-labs/blob/main/02-seminar-03.ipynb) |
| [`03-exercise-04.ipynb`](./03-exercise-04.ipynb) | Выполненное четвёртое практическое задание | [Открыть в Colab](https://colab.research.google.com/github/AndrMiAl/ml-neural-networks-labs/blob/main/03-exercise-04.ipynb) |

Ноутбуки сохранены вместе с результатами выполнения, поэтому основные графики и выводы можно посмотреть прямо на GitHub.

## Стек

- Python;
- Jupyter Notebook;
- NumPy / Pandas;
- Matplotlib;
- scikit-learn;
- SciPy.

## Как запустить

Удобнее всего открыть ноутбуки в **Google Colab** или локальном Jupyter.

Локально:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

На Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

После запуска выберите нужный `.ipynb` и выполняйте ячейки сверху вниз.

## Зависимости

Основные библиотеки, используемые в ноутбуках, перечислены в [`requirements.txt`](./requirements.txt). В Google Colab большая часть окружения уже доступна, поэтому для быстрого просмотра удобнее использовать ссылки выше.

## Назначение

Репозиторий используется как учебная подборка решённых практических работ по ML и нейронным сетям.
