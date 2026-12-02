# Лабораторная работа П09: Kubernetes basics (minikube)

**Выполнил:** vsevolodbelonogov (sbelwork@gmail.com)

## Что сделано
1. Развёрнут однонодовый кластер Kubernetes через `minikube` с драйвером `docker`.
2. Собран образ `flask:v1` и загружен в `minikube` вместе с `redis:alpine`.
3. Описаны и применены манифесты `Deployment` и `Service` (`LoadBalancer` для Flask на порту `8000 -> 5000`, `ClusterIP` для Redis на порту `6379`).
4. Проверена работа приложения, балансировка между репликами и сохранение счётчика в Redis.
5. Выполнено обновление до `flask:v5` через Rolling Update (`kubectl set image` / `kubectl rollout status`).
6. Включён `ingress` addon и настроен ресурс `Ingress` для `devops-flask-app.com`.

## Структура
- `flask_redis/` — исходный код Flask-приложения (`app.py`, `requirements.txt`, `dockerfile`)
- `flask_redis_k8s/` — манифесты Kubernetes (`flask.yml`, `flask-service.yml`, `redis.yml`, `redis-service.yml`, `ingress.yml`)
- `screenshots/` — скриншоты выполнения этапов

## Скриншоты
- `01_minikube_status.png` — статус `minikube` и ноды кластера
- `02_minikube_images.png` — образы внутри `minikube`
- `03_k8s_pods_services.png` — запущенные поды и сервисы
- `04_flask_curl_v1.png` — проверка счётчика и балансировки
- `05_rolling_update.png` — обновление до `flask:v5`
- `06_ingress_check.png` — проверка `Ingress`

## Вывод
Освоены базовые сущности Kubernetes (`Pod`, `Deployment`, `ReplicaSet`, `Service`, `Ingress`), работа с `minikube`, обновление приложений без простоя (Rolling Update) и маршрутизация HTTP-трафика.
