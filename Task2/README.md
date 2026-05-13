# Task 2 — Динамическое масштабирование

Тестовое приложение: `ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993`. Эндпоинты:
- `GET /` — возвращает идентификатор пода;
- `GET /metrics` — Prometheus-метрики, в т.ч. `http_requests_total`.

Локально запущено в Minikube (драйвер docker, namespace `insuretech-task2`).

---

## Часть 1 — HPA по утилизации памяти

Файлы:
- `part1/namespace.yaml` — отдельный namespace.
- `part1/deployment.yaml` — Deployment, 1 начальная реплика, `resources.limits.memory=30Mi`.
- `part1/service.yaml` — Service `ClusterIP` на 8080.
- `part1/hpa.yaml` — HPA v2, `Resource: memory`, target utilization **80%**, `minReplicas=1`, `maxReplicas=10`.
- `part1/locustfile.py` — сценарий.
- `part1/screenshots/` — выгрузка логов и CSV:
  - `hpa-scaling-timeline.log` — каждые 30 секунд снимок `kubectl get hpa,pods` под нагрузкой;
  - `hpa-describe.log` — финальный `kubectl describe hpa` с timeline событий `SuccessfulRescale`;
  - `events.log` — `kubectl get events --sort-by .lastTimestamp`;
  - `locust.log`, `locust-stats.csv`, `locust-stats-history.csv` — отчёт Locust.

Шаги, которые я выполнил:

```bash
# Загрузил образ Я.Практикума в minikube
docker pull --platform=linux/amd64 ghcr.io/yandex-practicum/scaletestapp@sha256:eff20...
docker tag ghcr.io/yandex-practicum/scaletestapp@sha256:eff20... scaletestapp:practicum
minikube image load scaletestapp:practicum

# Включил аддоны
minikube addons enable metrics-server
minikube addons enable dashboard

# Применил манифесты (дважды из-за порядка создания namespace)
kubectl apply -f part1/

# Запустил нагрузку (Locust headless, 100 users, 180s)
python3 -m venv .venv && .venv/bin/pip install locust
.venv/bin/locust -f part1/locustfile.py --host=http://localhost:8080 \
  --headless --users 100 --spawn-rate 10 --run-time 180s
```

**Результат:** HPA увеличил реплики `1 → 2 → 3 → 5 → 7 → 9` за 3 минуты под нагрузкой ~32 RPS; видно в `hpa-scaling-timeline.log` и в событиях HPA в `hpa-describe.log`.

---

## Часть 2 — HPA по RPS через Prometheus

Файлы:
- `part2/prometheus-values.yaml` — values для helm-чарта `kube-prometheus-stack` (только Prometheus + Operator, без Grafana/Alertmanager для экономии ресурсов).
- `part2/service-monitor.yaml` — `ServiceMonitor`, который говорит Prometheus скрейпить `/metrics` подов сервиса `testapp` каждые 5 секунд.
- `part2/adapter-values.yaml` — values для `prometheus-adapter` с правилом:
  `http_requests_total` → `http_requests_per_second` = `sum(rate(http_requests_total[1m])) by (namespace, pod)`.
- `part2/hpa.yaml` — HPA v2 с `type: Pods`, метрика `http_requests_per_second`, **target 10 RPS на под**, `min=1`, `max=10`.
- `part2/screenshots/`:
  - `prometheus-targets-and-query.log` — список активных таргетов в Prometheus (job=testapp, health=up для каждого пода) и инстант-запрос `http_requests_total`;
  - `custom-metrics-api-discovery.json` — `kubectl get --raw /apis/custom.metrics.k8s.io/v1beta1` (метрика зарегистрирована);
  - `custom-metric-values.json` — текущие значения `http_requests_per_second` по подам;
  - `hpa-scaling-timeline-rps.log` — снапшоты HPA под новой нагрузкой;
  - `hpa-describe-rps.log` — финальный `describe hpa` со событиями.

Шаги:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kps prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f part2/prometheus-values.yaml
kubectl apply -f part2/service-monitor.yaml
helm install prometheus-adapter prometheus-community/prometheus-adapter \
  -n monitoring -f part2/adapter-values.yaml

# Проверка, что custom metric доступна
kubectl get --raw \
  "/apis/custom.metrics.k8s.io/v1beta1/namespaces/insuretech-task2/pods/*/http_requests_per_second"

# Применяю HPA по RPS (заменяет HPA из части 1)
kubectl apply -f part2/hpa.yaml

# Прогон нагрузки
.venv/bin/locust -f part1/locustfile.py --host=http://localhost:8080 \
  --headless --users 200 --spawn-rate 20 --run-time 180s
```

**Результат:** см. `hpa-scaling-timeline-rps.log` и `hpa-describe-rps.log` — реплики реагируют именно на RPS.
