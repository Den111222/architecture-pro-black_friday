# pymongo-api

## Как запустить

Запускаем mongodb и приложение

```shell
docker compose up -d
```

Заполняем mongodb данными

```shell
./scripts/mongo-init.sh
```

## Как проверить

### Если вы запускаете проект на локальной машине

Откройте в браузере http://localhost:8080

### Если вы запускаете проект на предоставленной виртуальной машине

Узнать белый ip виртуальной машины

```shell
curl --silent http://ifconfig.me
```

Откройте в браузере http://<ip виртуальной машины>:8080

## Доступные эндпоинты

Список доступных эндпоинтов, swagger http://<ip виртуальной машины>:8080/docs

# Решение
## 1. Задание-1
### 1.1 Шардирование
```mermaid
graph TB
    subgraph Docker_Host["Docker Host"]
        subgraph App["Приложение"]
            API[pymongo-api<br/>kazhem/pymongo_api:1.0.0<br/>:8080]
        end

        subgraph MongoDB["MongoDB"]
            CFG[ConfigSrv<br/>:27019]
            MONGOS[Mongos<br/>:27017]
            S1[Shard1<br/>:27018]
            S2[Shard2<br/>:27020]
        end

        API -->|"Запросы"| MONGOS
        MONGOS --> CFG
        MONGOS --> S1
        MONGOS --> S2
    end
```
### 1.2 Шардирование + репликация
```mermaid
graph TB
    subgraph Docker_Host["Docker Host"]
        subgraph App["Приложение"]
            API[pymongo-api<br/>kazhem/pymongo_api:1.0.0<br/>:8080]
        end

        subgraph MongoDB["MongoDB Cluster"]
            CFG[ConfigSrv<br/>:27019]
            MONGOS[Mongos<br/>:27017]
            
            subgraph RS1["Replica Set Shard1"]
                S1_PRI[shard1-1<br/>Primary :27018]
                S1_SEC1[shard1-2<br/>Secondary :27021]
                S1_SEC2[shard1-3<br/>Secondary :27022]
                S1_PRI --> S1_SEC1
                S1_PRI --> S1_SEC2
            end
            
            subgraph RS2["Replica Set Shard2"]
                S2_PRI[shard2-1<br/>Primary :27020]
                S2_SEC1[shard2-2<br/>Secondary :27023]
                S2_SEC2[shard2-3<br/>Secondary :27024]
                S2_PRI --> S2_SEC1
                S2_PRI --> S2_SEC2
            end
        end

        API --> MONGOS
        MONGOS --> CFG
        MONGOS --> S1_PRI
        MONGOS --> S2_PRI
        MONGOS -.->|Read Preference| S1_SEC1
        MONGOS -.->|Read Preference| S2_SEC1
    end
```
### 1.3 Кеширование
```mermaid
graph TB
    subgraph Docker_Host["Docker Host"]
        subgraph App["Приложение"]
            API[pymongo-api<br/>kazhem/pymongo_api:1.0.0<br/>:8080]
        end

        subgraph Cache["Кеширование"]
            REDIS[Redis<br/>:6379]
        end

        subgraph MongoDB["MongoDB Cluster"]
            CFG[ConfigSrv<br/>:27019]
            MONGOS[Mongos<br/>:27017]
            
            subgraph RS1["Shard1 Replica Set"]
                S1_PRI[shard1-1 :27018]
                S1_SEC1[shard1-2 :27021]
                S1_SEC2[shard1-3 :27022]
            end
            
            subgraph RS2["Shard2 Replica Set"]
                S2_PRI[shard2-1 :27020]
                S2_SEC1[shard2-2 :27023]
                S2_SEC2[shard2-3 :27024]
            end
        end

        API --> REDIS
        API --> MONGOS
        MONGOS --> CFG
        MONGOS --> S1_PRI
        MONGOS --> S2_PRI
    end
```
### 1.4 API Gateway + Consul
```mermaid
graph TB
    subgraph Docker_Host["Docker Host"]
        subgraph Gateway["API Gateway"]
            NGINX[API Gateway<br/>:80]
        end
        
        subgraph Discovery["Service Discovery"]
            CONSUL[Consul<br/>:8500]
        end

        subgraph App["Приложение (3 инстанса)"]
            API1[pymongo-api-1<br/>:8081]
            API2[pymongo-api-2<br/>:8082]
            API3[pymongo-api-3<br/>:8083]
        end

        subgraph Cache["Кеширование"]
            REDIS[Redis<br/>:6379]
        end

        subgraph MongoDB["MongoDB Cluster"]
            MONGOS[Mongos<br/>:27017]
            CFG[ConfigSrv<br/>:27019]
            S1_RS[Shard1 Replica Set]
            S2_RS[Shard2 Replica Set]
        end
    end

    subgraph Users["Пользователи"]
        USER[Пользователи]
    end

    USER -->|"HTTP"| NGINX
    NGINX -->|"балансировка"| API1
    NGINX -->|"балансировка"| API2
    NGINX -->|"балансировка"| API3
    
    API1 -->|"регистрация"| CONSUL
    API2 -->|"регистрация"| CONSUL
    API3 -->|"регистрация"| CONSUL
    CONSUL -->|"health check"| NGINX
    
    API1 --> REDIS
    API2 --> REDIS
    API3 --> REDIS
    
    API1 --> MONGOS
    API2 --> MONGOS
    API3 --> MONGOS
    
    MONGOS --> CFG
    MONGOS --> S1_RS
    MONGOS --> S2_RS
```
### 1.5 CDN
```mermaid
graph TB
    subgraph Global["Глобальная инфраструктура"]
        subgraph CDN["CDN"]
            CDN_RU[CDN Russia]
            CDN_EU[CDN Europe]
            CDN_ASIA[CDN Asia]
        end

        subgraph Origin["Основная инфраструктура"]
            subgraph Gateway["API Gateway"]
                NGINX[API Gateway :80]
            end
            
            subgraph Discovery["Service Discovery"]
                CONSUL[Consul :8500]
            end

            subgraph App["Application (3x)"]
                API1[pymongo-api-1]
                API2[pymongo-api-2]
                API3[pymongo-api-3]
            end

            subgraph Cache["Redis"]
                REDIS[Redis :6379]
            end

            subgraph MongoDB["MongoDB"]
                MONGOS[Mongos]
                CFG[ConfigSrv]
                S1_RS[Shard1 RS]
                S2_RS[Shard2 RS]
            end

            subgraph Static["Static Storage"]
                S3[Object Storage]
            end
        end
    end

    USER_RU[ru User] -->|static| CDN_RU
    USER_EU[bg User] -->|static| CDN_EU
    USER_ASIA[ch User] -->|static| CDN_ASIA
    
    USER_RU -->|API| NGINX
    USER_EU -->|API| NGINX
    USER_ASIA -->|API| NGINX
    
    CDN_RU -->|pull| S3
    CDN_EU -->|pull| S3
    CDN_ASIA -->|pull| S3
    
    NGINX --> API1
    NGINX --> API2
    NGINX --> API3
    
    API1 & API2 & API3 --> CONSUL
    CONSUL --> NGINX
    
    API1 & API2 & API3 --> REDIS
    API1 & API2 & API3 --> MONGOS
```
## 2. Задание-2
[README.md](mongo-sharding/README.md)
## 3. Задание-3
[README.md](mongo-sharding-repl/README.md)
## 4. Задание-4
[README.md](sharding-repl-cache/README.md)
## 5. Задание-5
```mermaid
graph TB
    subgraph Docker_Host["Docker Host"]
        subgraph Gateway["API Gateway Layer"]
            NGINX[API Gateway<br/>Traefik/Nginx<br/>:80]
        end
        
        subgraph Discovery["Service Discovery"]
            CONSUL[Consul<br/>:8500]
        end

        subgraph App["Application Layer (3 инстанса)"]
            API1[pymongo-api-1<br/>:8081]
            API2[pymongo-api-2<br/>:8082]
            API3[pymongo-api-3<br/>:8083]
        end

        subgraph Cache["Cache Layer"]
            REDIS[Redis<br/>:6379]
        end

        subgraph MongoDB["MongoDB Cluster"]
            MONGOS[Mongos<br/>:27017]
            CFG[ConfigSrv<br/>:27019]
            
            subgraph RS1["Shard1 Replica Set"]
                S1_PRI[shard1-1 :27018]
                S1_SEC1[shard1-2 :27021]
                S1_SEC2[shard1-3 :27022]
            end
            
            subgraph RS2["Shard2 Replica Set"]
                S2_PRI[shard2-1 :27020]
                S2_SEC1[shard2-2 :27023]
                S2_SEC2[shard2-3 :27024]
            end
        end
    end

    subgraph Clients["Клиенты"]
        USER[Пользователи]
    end

    USER -->|"HTTP запросы"| NGINX
    
    NGINX -->|"Round Robin"| API1
    NGINX -->|"Round Robin"| API2
    NGINX -->|"Round Robin"| API3
    
    API1 -->|"Регистрация / Health Check"| CONSUL
    API2 -->|"Регистрация / Health Check"| CONSUL
    API3 -->|"Регистрация / Health Check"| CONSUL
    
    CONSUL -->|"Service Discovery"| NGINX
    
    API1 -->|"Кеширование"| REDIS
    API2 -->|"Кеширование"| REDIS
    API3 -->|"Кеширование"| REDIS
    
    API1 -->|"Запросы"| MONGOS
    API2 -->|"Запросы"| MONGOS
    API3 -->|"Запросы"| MONGOS
    
    MONGOS --> CFG
    MONGOS --> S1_PRI
    MONGOS --> S2_PRI
```
### Пример
[compose.yaml](gatewey-consul/compose.yaml)
### Принцип работы:
* Регистрация сервисов: Каждый инстанс pymongo-api при старте регистрируется в Consul с указанием своего IP, порта и health check endpoint.
* Service Discovery: API Gateway периодически опрашивает Consul, получая актуальный список здоровых инстансов приложения.
* Балансировка: Gateway распределяет входящие запросы между инстансами:
* * Round Robin - равномерное распределение
* * Least Connections - отдаём запрос наименее загруженному
* * IP Hash - для sticky sessions
* Health Checking:
* * Consul периодически проверяет /health endpoint каждого инстанса
* * При падении инстанса он автоматически исключается из балансировки
## 6. Задание-6
```mermaid
graph TB
    subgraph Global["Глобальная инфраструктура"]
        subgraph CDN["CDN (Content Delivery Network)"]
            CDN_RU["CDN Edge Server<br/>Russia (Moscow)"]
            CDN_EU["CDN Edge Server<br/>Europe (Sofia)"]
            CDN_ASIA["CDN Edge Server<br/>Asia (Beijing)"]
        end

        subgraph Origin["Origin Infrastructure (Основной дата-центр)"]
            subgraph Gateway["API Gateway Layer"]
                GATEWAY["API Gateway (Traefik)<br/>:80"]
            end
            
            subgraph Discovery["Service Discovery"]
                CONSUL["Consul<br/>:8500"]
            end

            subgraph App["Application Layer (3 инстанса)"]
                API1["pymongo-api-1<br/>:8081"]
                API2["pymongo-api-2<br/>:8082"]
                API3["pymongo-api-3<br/>:8083"]
            end

            subgraph Cache["Cache Layer"]
                REDIS["Redis<br/>:6379"]
            end

            subgraph Static["Static Storage"]
                S3["Object Storage (S3/MinIO)<br/>Static files: CSS, JS, Images"]
            end

            subgraph MongoDB["MongoDB Cluster"]
                MONGOS["Mongos<br/>:27017"]
                CFG["ConfigSrv<br/>:27019"]
                
                subgraph RS1["Shard1 Replica Set"]
                    S1_PRI["shard1-1 :27018"]
                    S1_SEC1["shard1-2 :27021"]
                    S1_SEC2["shard1-3 :27022"]
                end
                
                subgraph RS2["Shard2 Replica Set"]
                    S2_PRI["shard2-1 :27020"]
                    S2_SEC1["shard2-2 :27023"]
                    S2_SEC2["shard2-3 :27024"]
                end
            end
        end
    end

    subgraph Users["Пользователи по регионам"]
        USER_RU["ru Пользователь (RUSSIA)"]
        USER_EU["🇪🇺 Пользователь (Europe)"]
        USER_ASIA["ch Пользователь (Asia)"]
    end

    %% Статический контент через CDN
    USER_RU -->|"1. Запрос статики (CSS/JS/Images)"| CDN_RU
    USER_EU -->|"1. Запрос статики (CSS/JS/Images)"| CDN_EU
    USER_ASIA -->|"1. Запрос статики (CSS/JS/Images)"| CDN_ASIA

    %% CDN тянет контент из Origin
    CDN_RU -->|"2. Cache Miss - Pull from Origin"| S3
    CDN_EU -->|"2. Cache Miss - Pull from Origin"| S3
    CDN_ASIA -->|"2. Cache Miss - Pull from Origin"| S3

    %% API запросы идут напрямую в Gateway
    USER_RU -->|"API запросы (/users, /orders и т.д.)"| GATEWAY
    USER_EU -->|"API запросы (/users, /orders и т.д.)"| GATEWAY
    USER_ASIA -->|"API запросы (/users, /orders и т.д.)"| GATEWAY

    %% Внутренняя коммуникация
    GATEWAY --> API1
    GATEWAY --> API2
    GATEWAY --> API3
    
    API1 --> CONSUL
    API2 --> CONSUL
    API3 --> CONSUL
    CONSUL --> GATEWAY
    
    API1 --> REDIS
    API2 --> REDIS
    API3 --> REDIS
    
    API1 --> MONGOS
    API2 --> MONGOS
    API3 --> MONGOS
    
    MONGOS --> CFG
    MONGOS --> S1_PRI
    MONGOS --> S2_PRI
```
Как работает CDN в данной архитектуре:
```mermaid
sequenceDiagram
    participant User as Пользователь (RU)
    participant CDN as CDN Edge (Moscow)
    participant Origin as Origin Server (S3)
    participant API as API Gateway
    participant App as Application

    Note over User,CDN: Запрос статического контента
    User->>CDN: GET /styles.css
    alt Cache Hit
        CDN-->>User: 200 OK (from cache)
    else Cache Miss
        CDN->>Origin: GET /styles.css
        Origin-->>CDN: 200 OK (file)
        CDN-->>User: 200 OK (cached)
    end

    Note over User,API: Запрос API (динамический)
    User->>API: GET /users/users
    API->>App: Forward request
    App-->>API: JSON response
    API-->>User: 200 OK
```

| Тип контента | CDN | API Gateway | Причина |
|--------------|-----|-------------|---------|
| CSS/JS файлы | ✅ | ❌ | Статика, можно кешировать |
| Изображения | ✅ | ❌ | Статика, большой размер |
| HTML страницы | ✅ | ❌ | Можно кешировать на уровне CDN |
| API ответы (/users) | ❌ | ✅ | Динамические данные |
| Заказы | ❌ | ✅ | Персональные данные |
| Корзина | ❌ | ✅ | Состояние пользователя |
## 7. Задание-7-10
[architecture_doc.md](docs/architecture_doc.md)
