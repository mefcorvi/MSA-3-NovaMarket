# Задание 3. Автомасштабирование по памяти (HPA)

## Манифесты

| Файл | Что внутри |
|---|---|
| [`deployment.yaml`](deployment.yaml) | `scaletestapp`, 1 реплика, порт 8080, лимит памяти **30Mi**, request 8Mi |
| [`service.yaml`](service.yaml) | Service типа NodePort на порт 8080 |
| [`hpa.yaml`](hpa.yaml) | HPA `autoscaling/v2`: память, **80%** утилизации, 1–10 реплик |
| [`locustfile.py`](locustfile.py) | Сценарий нагрузки из задания |

**Почему request 8Mi.** HPA считает утилизацию памяти от `requests`, а не от `limits`. Приложение в покое занимает ~1–2Mi, под нагрузкой самый нагруженный под доходил до 20Mi. В пробном прогоне с request 20Mi утилизация поднялась только до 38%, и порог 80% не срабатывал. С request 8Mi порог 80% (~6,4Mi в среднем на под) срабатывает заметно раньше, чем под упирается в лимит 30Mi и получает OOMKill.

## Как запускалось

```sh
minikube start --driver=podman --container-runtime=containerd
minikube addons enable metrics-server
minikube addons enable dashboard
kubectl apply -f deployment.yaml -f service.yaml -f hpa.yaml
minikube service scaletestapp --url          # адрес для locust
locust -f locustfile.py --headless -H <url> -u 500 -r 10 -t 6m --csv results/locust
```

> **Особенность локального стенда.** Образ `ghcr.io/yandex-practicum/scaletestapp:latest` собран только под amd64, а стенд — Mac на arm64. Под эмуляцией QEMU Go-приложение падало с `SIGSEGV`. Поэтому для прогона образ собран из [официальных исходников](https://github.com/Yandex-Practicum/scaletestapp) под arm64 с локальным тегом и подставлен в кластер:
>
> ```sh
> minikube image build -t localhost/scaletestapp:arm64-local <путь к исходникам>
> kubectl set image deploy/scaletestapp scaletestapp=localhost/scaletestapp:arm64-local
> kubectl patch deploy scaletestapp --type=json \
>   -p='[{"op":"replace","path":"/spec/template/spec/containers/0/imagePullPolicy","value":"IfNotPresent"}]'
> ```
>
> Манифест в репозитории ссылается на официальный образ и на amd64-кластере работает без этих шагов.

## Результаты

Нагрузка: 500 пользователей, по 10 новых в секунду, 6 минут. Locust сделал **56 011 запросов, 0 ошибок**, ~156 RPS, медиана ответа 5 мс, максимум 65 мс.

### HPA увеличил число реплик с 1 до 4

Из `kubectl describe hpa` ([`results/hpa-describe.txt`](results/hpa-describe.txt)):

```
Normal  SuccessfulRescale  horizontal-pod-autoscaler  New size: 2; reason: memory resource utilization (percentage of request) above target
Normal  SuccessfulRescale  horizontal-pod-autoscaler  New size: 4; reason: memory resource utilization (percentage of request) above target
```

Утилизация памяти по журналу [`results/hpa-watch.log`](results/hpa-watch.log) (снимок `kubectl get hpa` и `kubectl top pods` каждые 15 с):

| Время | Память / цель | Реплики | Что происходит |
|---|---|---|---|
| 21:39:32 | 19% / 80% | 1 | Нагрузка только началась |
| 21:40:32 | **145%** / 80% | 1 → 2 | Порог превышен, HPA добавляет под |
| 21:41:33 | **129%** / 80% | 2 → 4 | Всё ещё выше цели, ещё два пода |
| 21:42:33 | 76% / 80% | 4 | Утилизация ниже цели, масштабирование остановилось |
| 21:45:30 | 78% / 80% | 4 | Нагрузка закончилась |
| 21:50:21 | 59% / 80% | 4 | Остывание |

### Дашборд Kubernetes под нагрузкой

![Дашборд: 4 пода scaletestapp](results/dashboard-under-load.png)

### Наблюдения

- **Обратного масштабирования за время теста не было.** После нагрузки утилизация осталась около 60%: Go не сразу отдаёт память ОС, а HPA уменьшает число реплик, только когда утилизация заметно ниже цели, и ждёт 5 минут стабилизации. Для приложений, которые держат память, это нормальное поведение — поэтому для веб-сервисов обычно добавляют метрику CPU или RPS (например, `http_requests_total` из `/metrics` через Prometheus Adapter).
- Нагрузка распределялась по подам неравномерно: locust держит keep-alive соединения, и новые поды получают их только по мере открытия новых.

Все файлы прогона — в [`results/`](results): статистика Locust (`locust_*.csv`, `locust-run.log`), журнал HPA, состояние кластера после нагрузки (`pods-after-load.txt`) и после остывания (`state-after-cooldown.txt`).
