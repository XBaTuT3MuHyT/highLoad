# Создание дашборда Grafana вручную (если импорт не работает)

Если импорт JSON не работает, создайте дашборд вручную по этой инструкции.

## Шаг 1: Создайте источник данных Prometheus

1. Configuration (⚙️) → Data Sources → Add data source
2. Выберите **Prometheus**
3. URL: `http://prometheus-kube-prometheus-prometheus:9090`
4. Нажмите **Save & Test**
5. Должно быть "Data source is working" ✅

## Шаг 2: Создайте новый дашборд

1. Dashboards → **New** → **New Dashboard**
2. Нажмите **Add visualization**

## Шаг 3: Создайте первую панель (RPS)

1. В правом верхнем углу панели найдите выпадающий список "Query"
2. Выберите **"Prometheus"** (если не выбран)
3. В поле запроса (внизу, где "Metrics browser" или пустое поле) введите:
   ```
   rate(service_rps_total[1m])
   ```
4. Нажмите **"Run query"** (синяя кнопка справа)
5. Если видите данные - отлично! Если нет - проверьте, что сервис работает и отправляете метрики
6. В правом верхнем углу нажмите **"Apply"**
7. Нажмите на название панели "Panel title" → измените на **"RPS"**
8. Нажмите **"Save dashboard"** (вверху справа)
9. Задайте имя: "Go Metrics Service Dashboard"

## Шаг 4: Добавьте вторую панель (Latency)

1. Нажмите **"Add"** → **"Visualization"** (или иконку + вверху)
2. Выберите источник данных **Prometheus**
3. Введите запрос:
   ```
   histogram_quantile(0.95, rate(service_latency_seconds_bucket[5m]))
   ```
4. Нажмите **"Run query"**
5. Нажмите **"Add query"** (чтобы добавить еще одну линию)
6. В новом запросе введите:
   ```
   histogram_quantile(0.99, rate(service_latency_seconds_bucket[5m]))
   ```
7. Нажмите **"Run query"**
8. Назовите панель: **"Request Latency"**
9. Нажмите **"Apply"**
10. Нажмите **"Save dashboard"**

## Шаг 5: Добавьте третью панель (Anomaly Rate)

1. **Add** → **Visualization**
2. Источник данных: **Prometheus**
3. Запрос:
   ```
   service_anomaly_rate
   ```
4. Название: **"Anomaly Rate"**
5. Apply → Save dashboard

## Шаг 6: Добавьте четвертую панель (Prediction)

1. **Add** → **Visualization**
2. Источник данных: **Prometheus**
3. Запрос:
   ```
   service_prediction_value
   ```
4. Название: **"Prediction Value"**
5. Apply → Save dashboard

## Готово!

Теперь у вас есть рабочий дашборд с 4 панелями. Все панели будут автоматически обновляться и показывать данные, когда сервис начнет отправлять метрики.

## Проверка работы

Отправьте тестовую метрику:
```bash
curl -X POST http://localhost:8080/metrics \
  -H "Content-Type: application/json" \
  -d '{"timestamp":1699123456,"cpu":50.5,"rps":100.0}'
```

Подождите 10-15 секунд и обновите дашборд (F5). Данные должны появиться на графиках.

