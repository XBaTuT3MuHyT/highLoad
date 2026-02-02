# Решение проблем с дашбордами Grafana

## Проблема: При импорте нет выбора Prometheus / Пустой дашборд

### Решение 1: Проверка источника данных

1. **Убедитесь, что источник данных создан:**
   - Configuration (⚙️) → Data Sources
   - Должен быть Prometheus в списке
   - Если нет - создайте его (см. инструкцию ниже)

2. **Проверьте правильность URL:**
   - Откройте Prometheus в списке источников данных
   - URL должен быть: `http://prometheus-kube-prometheus-prometheus:9090`
   - Нажмите "Save & Test"
   - Должно быть "Data source is working"

### Решение 2: Правильный импорт дашборда

После импорта JSON, если вы видите пустой дашборд:

1. **Нажмите на кнопку "Add visualization"** (это нормально для первого раза)

2. **Или откройте настройки дашборда:**
   - В правом верхнем углу нажмите на значок шестеренки ⚙️ (Dashboard settings)
   - Перейдите во вкладку **"Variables"**
   - Если есть переменная `datasource` - убедитесь, что она указывает на Prometheus

3. **Проверьте панели:**
   - В настройках дашборда перейдите во вкладку **"JSON Model"**
   - Найдите секцию `panels`
   - В каждой панели должна быть строка `"datasource"` с типом "prometheus"

### Решение 3: Ручное создание панели (если импорт не работает)

Если импорт не работает, создайте панель вручную:

1. **В пустом дашборде нажмите "Add visualization"**

2. **Выберите источник данных:**
   - В правом верхнем углу панели есть выпадающий список "Query"
   - Выберите **"Prometheus"**

3. **Добавьте запрос:**
   - В поле "Metrics browser" или "PromQL" введите:
     ```
     rate(service_rps_total[1m])
     ```
   - Нажмите "Run query"
   - Должны появиться данные

4. **Сохраните панель:**
   - Нажмите "Apply" в правом верхнем углу
   - Нажмите "Save dashboard"

### Решение 4: Альтернативный способ импорта

1. **Скопируйте JSON дашборда**

2. **В Grafana:**
   - Configuration → Data Sources → Prometheus
   - Запомните **UID** источника данных (он в URL или в настройках)

3. **Отредактируйте JSON:**
   - Замените все `${datasource}` на UID вашего Prometheus (например, `prometheus`)
   - Или замените на имя: `"Prometheus"`

4. **Импортируйте исправленный JSON**

### Решение 5: Проверка доступности метрик

Убедитесь, что метрики доступны:

1. **Проверьте сервис:**
   ```bash
   kubectl get pods -n metrics-service
   # Все поды должны быть Running
   ```

2. **Проверьте метрики напрямую:**
   ```bash
   # Если используете port-forward
   curl http://localhost:8080/metrics/prometheus | grep service_
   ```

3. **Проверьте Prometheus:**
   ```bash
   kubectl port-forward -n metrics-service svc/prometheus-kube-prometheus-prometheus 9090:9090
   # Откройте http://localhost:9090
   # В поиске введите: service_rps_total
   # Должны появиться метрики
   ```

### Решение 6: Создание простого дашборда вручную

Если ничего не помогает, создайте простой дашборд с нуля:

1. **Dashboards → New Dashboard → Add visualization**

2. **Выберите Prometheus как источник данных**

3. **Добавьте первый запрос (RPS):**
   - Query: `rate(service_rps_total[1m])`
   - Legend: `{{status}}`
   - Нажмите "Run query"

4. **Сохраните панель:**
   - Title: "RPS"
   - Apply → Save dashboard

5. **Добавьте еще панели:**
   - Нажмите "Add" → "Visualization"
   - Повторите для других метрик:
     - Latency: `histogram_quantile(0.95, rate(service_latency_seconds_bucket[5m]))`
     - Anomaly Rate: `service_anomaly_rate`
     - Prediction: `service_prediction_value`

## Быстрая проверка

Выполните эти команды для диагностики:

```bash
# 1. Проверка подов
kubectl get pods -n metrics-service

# 2. Проверка метрик сервиса
curl http://localhost:8080/metrics/prometheus | grep -E "service_rps_total|service_anomaly_rate"

# 3. Проверка Prometheus
kubectl get svc -n metrics-service | grep prometheus

# 4. Проверка источников данных в Grafana
# (через UI: Configuration → Data Sources)
```

Если метрики не появляются - сервис не отправляет данные в Prometheus. Убедитесь, что:
- Сервис запущен и работает
- Отправляете метрики через API: `curl -X POST http://localhost:8080/metrics -H "Content-Type: application/json" -d '{"timestamp":1699123456,"cpu":50.5,"rps":100.0}'`
- Prometheus настроен на сбор метрик с сервиса

