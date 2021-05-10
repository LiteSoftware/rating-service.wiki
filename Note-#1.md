Спроектировать таблицу(уже есть):
id
model_id
test_id - какой тест(cpu, gpu, ...)
step_id - этап теста( может быть много)
start_time - начальное время
end_time - конечное время для этапа

1. addResult - Добавить результаты тестирования производительности
Получить модель по заголовкам(отправить запрос в https://develop.srcblog.ru/devicespecifications_parser/api/checkModifiedData/)
Распарсить  JSON
Сохранить результаты для полученной модели

2. Вывод рейтинга
