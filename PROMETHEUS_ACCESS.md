# Доступ к Prometheus

## Нужен ли доступ к Prometheus напрямую?

**Краткий ответ:** Для работы Grafana - НЕТ. Для проверки и отладки - ДА.

Grafana подключается к Prometheus внутри кластера Kubernetes, поэтому вам не нужен port-forward для Prometheus, чтобы Grafana работал.

Но прямой доступ к Prometheus полезен для:
- Проверки, что метрики собираются
- Отладки запросов PromQL
- Просмотра targets (что Prometheus скрейпит)

## Как получить доступ к Prometheus

### Вариант 1: Port-forward (для локального доступа)

В отдельном терминале выполните:

```bash
kubectl port-forward -n metrics-service svc/prometheus-kube-prometheus-prometheus 9090:9090
```

Теперь Prometheus доступен на `http://localhost:9090`

**Что вы увидите:**
- Интерфейс Prometheus
- Вкладка "Status" → "Targets" - список всех целей для скрейпинга
- Вкладка "Graph" - можно вводить PromQL запросы напрямую

### Вариант 2: Проверка через kubectl (без браузера)

```bash
# Проверить, что Prometheus запущен
kubectl get pods -n metrics-service | grep prometheus

# Посмотреть логи
kubectl logs -n metrics-service deployment/prometheus-kube-prometheus-prometheus

# Проверить targets через API
kubectl port-forward -n metrics-service svc/prometheus-kube-prometheus-prometheus 9090:9090
# Затем в другом терминале:
curl http://localhost:9090/api/v1/targets
```

## Проверка работы Prometheus

### 1. Проверка targets

После запуска port-forward откройте `http://localhost:9090`:
1. Перейдите в **Status** → **Targets**
2. Должен быть target для `go-service` со статусом **UP**
3. Если статус **DOWN** - проверьте, что сервис запущен

### 2. Проверка метрик

1. Перейдите в **Graph**
2. В поле запроса введите: `service_rps_total`
3. Нажмите **Execute**
4. Должны появиться метрики (если сервис работал и отправлял данные)

### 3. Проверка через API

```bash
# Список всех метрик
curl http://localhost:9090/api/v1/label/__name__/values | grep service_

# Значение конкретной метрики
curl 'http://localhost:9090/api/v1/query?query=service_rps_total'
```

## Что делать, если Prometheus не доступен?

### Проблема: Port-forward не работает

```bash
# Проверьте, что сервис существует
kubectl get svc -n metrics-service | grep prometheus

# Проверьте поды
kubectl get pods -n metrics-service | grep prometheus

# Если подов нет - Prometheus не установлен
helm list -n metrics-service
```

### Проблема: Prometheus не собирает метрики

1. Проверьте targets в Prometheus UI:
   - Status → Targets
   - Должен быть endpoint для go-service

2. Проверьте аннотации на подах:
   ```bash
   kubectl get pod -n metrics-service -l app=go-service -o yaml | grep prometheus.io
   ```
   Должны быть:
   - `prometheus.io/scrape: "true"`
   - `prometheus.io/port: "8080"`
   - `prometheus.io/path: "/metrics/prometheus"`

3. Проверьте метрики напрямую с пода:
   ```bash
   kubectl exec -n metrics-service deployment/go-service -- wget -qO- http://localhost:8080/metrics/prometheus | head -20
   ```

## Итог

- **Для Grafana:** Prometheus port-forward НЕ нужен, Grafana подключается внутри кластера
- **Для отладки:** Prometheus port-forward полезен - запустите его для проверки метрик
- **URL в Grafana:** `http://prometheus-kube-prometheus-prometheus:9090` (внутренний адрес в кластере)

