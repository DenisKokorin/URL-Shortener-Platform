# URL Shortener Platform

Полнофункциональный микросервис для сокращения ссылок, развернутый в кластере Kubernetes с полноценным стеком мониторинга и автоматизированным управлением инфраструктурой.

## 🛠 Стек технологий

* **Backend:** [Go](https://go.dev/)
(https://github.com/DenisKokorin/url-shortener)
* **Database:** [PostgreSQL](https://www.postgresql.org/) 
* **Orchestration:** [Kubernetes](https://kubernetes.io/) 
* **Package Management:** [Helm v3](https://helm.sh/)
* **Infrastructure:** Nginx Ingress Controller
* **Observability:** Prometheus & Grafana

---

## 🏗 Принцип работы

Система построена на микросервисной архитектуре и взаимодействует следующим образом:

1.  **Ingress Nginx:** выступает в роли единой точки входа, распределяя трафик по доменным именам `url-shortener.local` и `grafana.local`.
2.  **Go Application:** 
* `POST /`: принимает длинный URL, генерирует уникальный короткий хэш и сохраняет пару в базу данных.
* `GET /{hash}`: ищет оригинальный URL в базе возвращает его.
3.  **PostgreSQL:** хранит данные персистентно. Вынесен в отдельный релиз для независимого масштабирования и управления.
4.  **Prometheus:** автоматически обнаруживает приложение через `ServiceMonitor` и собирает метрики (HTTP запросы, состояние Go Runtime).
5.  **Grafana:** визуализирует собранные данные, предоставляя дашборды по здоровью кластера и производительности приложения.

---

## 🚀 Развертывание проекта

### 1. Подготовка окружения
Запустите Minikube с ресурсами, достаточными для работы тяжелого стека мониторинга:
```bash
minikube start --memory 8192 --cpus 4
minikube addons enable ingress
```

Настройте локальный DNS в файле hosts
```plaintext
127.0.0.1  url-shortener.local
127.0.0.1  grafana.local
``` 

### 2. Развертывание базы данных (PostgreSQL)
База данных устанавливается отдельно от основного чарта:
```bash
helm repo add bitnami [https://charts.bitnami.com/bitnami](https://charts.bitnami.com/bitnami)
helm install my-postgres-release bitnami/postgresql
```

### 3. Развертывание приложения и мониторинга
Сначала синхронизируйте зависимости для мониторинга, а затем установите проект:
```bash
helm dependency update ./charts/url-shortener
helm install url-shortener-release ./chart
```
### 4. Доступ к сервисам
Для того чтобы адреса в зоне .local стали доступны, запустите туннель (не закрывайте терминал):
```bash
minikube tunnel
```

## 📊 Мониторинг и метрики
Доступ к интерфейсам:
* Приложение: http://url-shortener.local

* Grafana: http://grafana.local (Login: `admin`, Password: `prom-operator`)