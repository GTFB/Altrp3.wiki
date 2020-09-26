Reports - аналог Editor, только для документов и электронных писем. Изначально проектировался как альтернативное решение для Editor.

### Расположение модуля
`resources/modules/altrp-reports/src`

### Бекенд
`app/Http/Controllers/ReportsController.php`

### Структура проекта
* `resources/modules/altrp-reports/src/widgets` - виджеты
* `resources/modules/altrp-reports/src/store` - глобальное хранилище данных
* `resources/modules/altrp-reports/src/scss` - стили
* `resources/modules/altrp-reports/src/icons` - иконки
* `resources/modules/altrp-reports/src/hooks` - кастомные хуки для управление данными
* `resources/modules/altrp-reports/src/helpers` - функции помощники
* `resources/modules/altrp-reports/src/components` - основные компоненты редактора
* `resources/modules/altrp-reports/src/components/settings` - контроллеры глобальных настроек
* `resources/modules/altrp-reports/src/components/painter/controls` - контроллеры настроек для секций и виджетов

Подробнее о разработке виджетов для редактора [здесь](https://github.com/chuikoffru/rrbe/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2%D0%B8%D0%B4%D0%B6%D0%B5%D1%82%D0%BE%D0%B2-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B0)

### Разработка и сборка
Сборка и девелопмент проекта происходит с помощью react-scripts:
```
"reports:dev": "cd resources/modules/altrp-reports && PORT=3010 react-scripts start",
"reports:build": "rm -rf public/modules/altrp-reports && cd resources/modules/altrp-reports && PUBLIC_URL=/modules/reports/ react-scripts build",
"reports:move": "mv -f resources/modules/altrp-reports/build public/modules/reports"
```

Для запуска режима разработчика используйте `npm run reports:dev`. 
Когда нужно сделать сборку - `npm run reports:build` и сразу `npm run reports:move`

