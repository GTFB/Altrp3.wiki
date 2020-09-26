### Расположение виджета:
`resources/modules/editor/src/js/components/altrp-map`
Входной файл - `AltrpMap.js`

### Стили
`resources/modules/editor/src/sass/altrp-map.scss`

### Бекенд
`app/Http/Controllers/MapsController.php`

### Данные для отрисовки полигонов:
```
[
  {id: 1, name: "Москва", polygon: [...]}
]
```

Пример запроса:
```
select r04_districts.id, name, polygon from r04_districts left join r04_districts_polygons on r04_districts_polygons.distric_id=r04_districts.id
```

Желательно в дальнейшем разделить конструктор карт и интерактивные карты - сделать их разными виджетами. 
Легче будет поддерживать и развивать.