# Соглашения по кодингу

Явное указание класса:

`return $this->hasOne(Phone::class);`

`Route::apiResource('phones', PhotoController::class);`

- [ ] Решить вопрос с prettier для кода (Сейчас в кометы залетает > 50% мусора!)
- [ ] Настройка IDE
- [ ] Использование коллекций
- [ ] Работа с датой

## Routing

- [ ] Если возможно разделять Site/CRM/Mobile роуты

## CRUD

[Быстрый старт](https://github.com/AlexFN/test_docs/wiki/CRUD-quick-start)

- [ ] Расписать новый метод `update`
- [ ] Расписать создание на фронте
- [ ] Запрограмить cli

## API 
- [ ] Версионирование API 
- [ ] Внутренние запросы к API

Возможное решение: [GitHub - dingo/api: A RESTful API package for the Laravel and Lumen frameworks.](https://github.com/dingo/api)

## DB
- [ ] Выработать правила для работы с ценами, почему не используем эту библиотеку - [GitHub - moneyphp/money: PHP implementation of Fowler’s Money pattern.](https://github.com/moneyphp/money)