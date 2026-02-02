# Исправление: Prometheus не видит go-service

## Проблема

В Prometheus → Status → Targets нет target для `go-service`, или target отображается как "dropped" (отброшен).

## Причины

1. **ServiceMonitor не имеет метки `release: prometheus`** - Prometheus Operator использует селектор `release: prometheus` для поиска ServiceMonitor.

2. **Service не имеет метки `app: go-service`** - ServiceMonitor находит Service по метке `app`, но если Service не имеет меток, Prometheus не может связать ServiceMonitor с Service и отбрасывает targets.

## Решение

Оба исправления уже применены в `k8s/deploy-all.yaml`:

1. ServiceMonitor имеет метку `release: prometheus`
2. Service имеет метку `app: go-service`

### Шаг 1: Применить обновленный манифест

```bash
kubectl apply -f k8s/deploy-all.yaml
```

### Шаг 2: Проверить ServiceMonitor

```bash
kubectl get servicemonitor go-service-monitor -n metrics-service -o yaml
```

Убедитесь, что есть метка: `release: prometheus`

### Шаг 3: Дождаться обновления (30-60 секунд)

Prometheus Operator автоматически обновит конфигурацию. Или перезапустите Prometheus для быстрого обновления:

```bash
kubectl rollout restart statefulset prometheus-prometheus-kube-prometheus-prometheus -n metrics-service
```

### Шаг 4: Проверить в Prometheus

1. Подождите 30-60 секунд
2. Откройте Prometheus: `http://localhost:9090`
3. Перейдите в **Status** → **Targets**
4. Обновите страницу (F5)
5. Должен появиться: `serviceMonitor/metrics-service/go-service-monitor/0` со статусом **UP**

## Проверка метрик

После появления target, проверьте метрики:

```bash
# В Prometheus UI: Graph → введите запрос
rate(service_rps_total[1m])

# Или через API
curl 'http://localhost:9090/api/v1/query?query=service_rps_total'
```

## Если target все еще не появляется

### Проверка 1: Метки ServiceMonitor

```bash
kubectl get servicemonitor go-service-monitor -n metrics-service -o yaml | grep -A 5 labels
```

Должно быть:
```yaml
labels:
  app: go-service
  release: prometheus
```

### Проверка 2: Селектор Prometheus

```bash
kubectl get prometheus prometheus-kube-prometheus-prometheus -n metrics-service -o yaml | grep -A 3 serviceMonitorSelector
```

Должно быть:
```yaml
serviceMonitorSelector:
  matchLabels:
    release: prometheus
```

### Проверка 3: Метки сервиса

```bash
kubectl get svc go-service -n metrics-service -o yaml | grep -A 3 selector
```

Должно быть:
```yaml
selector:
  app: go-service
```

### Проверка 4: Метрики доступны

```bash
kubectl exec -n metrics-service deployment/go-service -- wget -qO- http://localhost:8080/metrics/prometheus | grep service_rps_total
```

Должны быть метрики с префиксом `service_`.
