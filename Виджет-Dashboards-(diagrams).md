### Расположение виджета Dashboards
`resources/modules/editor/src/js/components/altrp-dashboards`

### Расположение компонентов диаграм:
`resources/modules/admin/src/components/dashboard/`

### Бекенд
`app/Http/Controllers/DashboardsController.php`

### Стили
`resources/modules/editor/src/sass/_altrp-dashboards.scss`

### Что должны возвращать SQL запросы для диаграм?
Массив объектов вида:

```
[
  {key: 1, data: 10},
  {key: 2, data: 20}
]
```

Пример:
```
SELECT count(*) as data,`district_id` as `key` FROM `r04_companies` WHERE `district_id` IS NOT NULL GROUP BY `district_id`
```

[Документация](https://reaviz.io/?path=/docs/docs-chart-types-bar-chart--page)

### Что должны возвращать SQL запросы для параметров фильтрации?
Массив объектов вида:
```
[
  {label: "Лейбл", value: 1}
]
```
Пример:
```
SELECT `id` as `value`, `view` as `label` FROM `r04_kinds`
```