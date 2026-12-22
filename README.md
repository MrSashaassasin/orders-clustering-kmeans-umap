# Orders Clustering — K-Means & UMAP

> Кластеризация данных заказов с оценкой качества разбиения и визуализацией в пространстве UMAP.

---

## О проекте

В ноутбуке выполняется сегментация заказов методами обучения без учителя с подбором числа кластеров и интерактивной визуализацией.

---

## Ключевые особенности

* Масштабирование признаков перед кластеризацией.
* Кластеризация `KMeans` с метриками `silhouette_score` и `calinski_harabasz_score`.
* Снижение размерности через UMAP и интерактивные графики Plotly.

---

## Технологический стек

| Компонент | Технология |
| :--- | :--- |
| Язык | Python 3.x |
| Кластеризация | scikit-learn (`KMeans`, `StandardScaler`) |
| Снижение размерности | UMAP (`umap-learn`) |
| Визуализация | Plotly, Matplotlib, Seaborn |

---

## Структура проекта

```text
orders-clustering-kmeans-umap/
├── orders_clustering.ipynb
└── README.md
```

---

## Автор

| Имя | GitHub | Почта |
| :--- | :--- | :--- |
| **Малахов Александр Александрович** | [@MrSashaassasin](https://github.com/MrSashaassasin) | mrsashaassasin9@gmail.com |
