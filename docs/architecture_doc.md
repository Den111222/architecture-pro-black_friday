# Для задания - 7
## 1. Коллекция orders (Заказы)
```json
{
  "_id": ObjectId("..."),
  "orderId": "ORD-2024-001234",
  "clientId": "CUST-56789",
  "createdAt": ISODate("2024-01-15T10:30:00Z"),
  "updatedAt": ISODate("2024-01-15T10:30:00Z"),
  "items": [
    {
      "productId": "PROD-123",
      "name": "Смартфон X",
      "quantity": 1,
      "price": 49999,
      "category": "electronics"
    }
  ],
  "status": "delivered",
  "totalAmount": 49999,
  "geoZone": "moscow",
  "deliveryAddress": {
    "city": "Moscow",
    "street": "Tverskaya",
    "house": "15"
  }
}
```
#### Индексы:
###### Для поиска истории заказов пользователя
```javascript
db.orders.createIndex({ "clientId": 1, "createdAt": -1 })
```
###### Уникальный индекс для orderId
```javascript
db.orders.createIndex({ "orderId": 1 }, { unique: true })
```
###### Для поиска по статусу и дате
```javascript
db.orders.createIndex({ "status": 1, "createdAt": 1 })
```
#### Шардирование
```javascript
sh.shardCollection("shop.orders", { "clientId": "hashed" })
```
#### Обоснование выбора шард-ключа

| Критерий | Обоснование |
|----------|-------------|
| Тип шардирования | Hashed (хешированный) |
| Шард-ключ | `clientId` |
| Почему не range? | Заказы создаются равномерно от всех пользователей, нет естественного диапазона |
| Преимущества | Равномерное распределение, нет "горячих" точек |
| Запросы | Все запросы к заказам содержат `clientId` (история заказов пользователя) |

## 2. Коллекция products (Товары)
```json
{
  "_id": ObjectId("..."),
  "productId": "PROD-123",
  "name": "Смартфон X",
  "category": "electronics",
  "price": 49999,
  "stock": {
    "moscow": 150,
    "spb": 80,
    "ekaterinburg": 50,
    "kazan": 30
  },
  "attributes": {
    "color": "black",
    "memory": "256GB",
    "brand": "Samsung"
  },
  "createdAt": ISODate("..."),
  "updatedAt": ISODate("...")
}
```
#### Индексы:
###### Для поиска по категориям и фильтрации по цене
```javascript
db.products.createIndex({ "category": 1, "price": 1 })
```
###### Уникальный индекс для productId
```javascript
db.products.createIndex({ "productId": 1 }, { unique: true })
```
###### Для поиска по бренду
```javascript
db.products.createIndex({ "attributes.brand": 1 })
```
#### Шардирование
```javascript
sh.shardCollection("shop.products", { "category": 1 })
```
#### Обоснование выбора шард-ключа
| Критерий | Обоснование |
|----------|-------------|
| Тип шардирования | Range (диапазонный) |
| Шард-ключ | `category` |
| Почему не hashed? | Частые запросы по категориям, хеш разнесёт данные по разным шардам и замедлит поиск |
| Преимущества | Запросы по категориям идут на один шард, эффективный prefetching |
| Риски | Популярные категории (electronics) могут создать "горячий" шард |

## 3. Коллекция carts (Корзины)
```json
{
  "_id": "cart_67890",
  "userId": "CUST-56789",
  "sessionId": "SESSION_abc123",
  "items": [
    {
      "productId": "PROD-123",
      "quantity": 2,
      "price": 49999,
      "addedAt": ISODate("...")
    }
  ],
  "status": "active",  // active | ordered | abandoned
  "createdAt": ISODate("..."),
  "updatedAt": ISODate("..."),
  "expiresAt": ISODate("2024-01-22T10:30:00Z")  // TTL индекс
}
```
#### Индексы:
###### Поиск корзины гостя
```javascript
db.carts.createIndex({ "sessionId": 1, "status": 1 })
```
###### Поиск корзины пользователя
```javascript
db.carts.createIndex({ "userId": 1, "status": 1 })
```
###### TTL для автоматической очистки старых корзин
```javascript
db.carts.createIndex({ "expiresAt": 1 }, { expireAfterSeconds: 0 })
```
#### Шардирование
```javascript
sh.shardCollection("shop.carts", { "status": 1, "userId": 1 })
```
#### Обоснование выбора шард-ключа
| Критерий | Обоснование |
|----------|-------------|
| Тип шардирования | Composite (составной) |
| Шард-ключ | `{ status: 1, userId: 1 }` |
| Почему составной? | Активные корзины нужны часто, завершённые - редко |
| Преимущества | Активные корзины распределяются по userId, завершённые можно отдельно |
| Запросы | Всегда ищут `status: "active"` + `userId` или `sessionId` |

## Сводная таблица
|Коллекция | Шард-ключ | Тип шардирования | Основные запросы |
|----------|-------------|----------|-------------|
| orders | clientId | hashed | История заказов пользователя |
| products | category | range | Поиск по категориям и цене |
| carts | status, userId | composite | Активные корзины пользователей |

## Команды для создания коллекций
###### Включение шардирования на БД
```javascript
sh.enableSharding("shop")
```
###### Создание коллекций с шардированием
```javascript
sh.shardCollection("shop.orders", { "clientId": "hashed" })
sh.shardCollection("shop.products", { "category": 1 })
sh.shardCollection("shop.carts", { "status": 1, "userId": 1 })
```
###### Создание индексов
```javascript
db.orders.createIndex({ "clientId": 1, "createdAt": -1 })
db.orders.createIndex({ "orderId": 1 }, { unique: true })
db.products.createIndex({ "category": 1, "price": 1 })
db.products.createIndex({ "productId": 1 }, { unique: true })
db.carts.createIndex({ "sessionId": 1, "status": 1 })
db.carts.createIndex({ "userId": 1, "status": 1 })
db.carts.createIndex({ "expiresAt": 1 }, { expireAfterSeconds: 0 })
```
## Риски и компромиссы
| Риск                    | Описание | Решение |
|-------------------------|----------|--------|
| Горячий шард products   | Категория "electronics" получает 70% запросов | Разбить категорию на подкатегории (electronics.smartphones, electronics.laptops) |
| Много запросов на userId | Если пользователь делает много заказов | Композитный индекс clientId + createdAt |
| Корзины без userId      | Гостевые корзины имеют только sessionId | Дополнительный индекс по sessionId |

# Для задания - 8
## Выявление и устранение «горячих» шардов
### 1. Метрики мониторинга для отслеживания состояния шардов
| Метрика               | Описание | Пороговое значение | Команда получения |
|-----------------------|---------|--------------------|-------------------|
| Чтения на шард        | Количество операций чтения в секунду на шард | > 70% от общего числа | db.currentOp() |
| Записи на шард        | Количество операций записи в секунду на шард | > 70% от общего числа | db.currentOp() |
| Размер данных на шард | Объём данных на каждом шарде | Отклонение > 20% от среднего | db.getSiblingDB("config").chunks.aggregate() |
| Количество чанков     | Число чанков на шард | Разница > 1000 чанков | sh.status() |
| Задержка запросов     | Время выполнения запросов к шарду | > 100ms для p95 | db.setProfilingLevel() |
| Кэш на шард           | Размер рабочего набора в памяти | > 80% RAM | db.serverStatus().wiredTiger.cache |
| QPS на шард           | Запросов в секунду на шард | > 5000 | db.serverStatus().opcounters |
#### Команды для сбора метрик:
* Распределение чанков по шардам
```javascript
db.getSiblingDB("config").chunks.aggregate([
  { $group: { _id: "$shard", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])
```
* Распределение документов по шардам
```javascript
sh.status(true)
```
* Статистика операций на шарде
```javascript
db.serverStatus().opcounters
```
* Задержка запросов
```javascript
db.setProfilingLevel(1, { slowms: 100 })
```
* Размер коллекции по шардам
```javascript
db.helloDoc.getShardDistribution()
```
#### Метрики для Prometheus + Grafana
```yaml
metrics:
  - name: mongodb_shard_operations_total
    type: counter
    labels: [shard, operation_type]
    
  - name: mongodb_shard_query_duration_seconds
    type: histogram
    labels: [shard, collection]
    
  - name: mongodb_chunk_count
    type: gauge
    labels: [shard, database, collection]
    
  - name: mongodb_shard_data_size_bytes
    type: gauge
    labels: [shard]
    
  - name: mongodb_hot_shard_ratio
    type: gauge
    formula: max_qps / avg_qps
    alert_threshold: 2.0
```
### 2. Выявление «горячих» шардов:
#### Автоматическое обнаружение:
##### Скрипт обнаружения горячего шарда
```javascript
function detectHotShard(threshold = 0.7) {
  const stats = db.getSiblingDB("config").chunks.aggregate([
    { $group: { _id: "$shard", count: { $sum: 1 } } }
  ]).toArray()
  
  const total = stats.reduce((sum, s) => sum + s.count, 0)
  const max = Math.max(...stats.map(s => s.count))
  const maxShard = stats.find(s => s.count === max)
  
  const ratio = max / total
  
  if (ratio > threshold) {
    print(`HOT SHARD DETECTED: ${maxShard._id} has ${(ratio * 100).toFixed(1)}% of chunks`)
    return { isHot: true, shard: maxShard._id, ratio: ratio }
  }
  
  return { isHot: false }
}
```
##### Проверка распределения документов
```javascript
function checkDocumentDistribution() {
  const config = db.getSiblingDB("config")
  const chunks = config.chunks.aggregate([
    { $lookup: { from: "shards", localField: "shard", foreignField: "_id", as: "shard_info" } },
    { $group: { _id: "$shard", docs: { $sum: "$numDocuments" } } }
  ]).toArray()
  
  const avgDocs = docs.reduce((a,b) => a + b.docs, 0) / docs.length
  docs.forEach(shard => {
    if (shard.docs > avgDocs * 1.5) {
      print(`Shard ${shard._id} has ${(shard.docs / avgDocs).toFixed(1)}x average documents`)
    }
  })
}
```
#### Пример вывода при обнаружении проблемы
```
HOT SHARD DETECTED: shard1ReplSet has 78.3% of chunks
Shard shard1ReplSet has 3.2x average documents
QPS on shard1ReplSet: 4500, other shards: 800
```
### 3. Устранение «горячих» шардов:
#### Стратегия 1: Разбиение (Splitting) горячих чанков
Разбить горячий чанк на более мелкие.
Результат: 1 большой чанк -> 3 маленьких.
```javascript
sh.splitAt("shop.products", { category: "electronics" }, { category: "electronics", productId: "1000" })
sh.splitAt("shop.products", { category: "electronics" }, { category: "electronics", productId: "5000" })
```
#### Стратегия 2: Перемещение (Moving) чанков
Переместить часть чанков на менее загруженный шард
```javascript
sh.moveChunk("shop.products", { category: "electronics", productId: { $lt: 5000 } }, "shard2ReplSet")
```
#### Стратегия 3: Изменение шард-ключа (Refinements):
* Добавить префикс к шард-ключу для популярной категории
```javascript
sh.refineCollectionShardKey("shop.products", { category: 1, subcategory: 1 })
```
* Или использовать hashed для проблемной категории
```javascript
sh.shardCollection("shop.products", { "category": "hashed", "productId": 1 })
```
#### Стратегия 4: Автоматическая балансировка:
* Включить автоматический балансировщик
```javascript
sh.startBalancer()
sh.setBalancerState(true)
```
* Настроить окно балансировки (например, ночью)
```javascript
sh.setBalancerWindow(1, 6)  // с 1:00 до 6:00
```
Установить порог дисбаланса
```javascript
sh.setBalancerThreshold(2)  // 2 чанка разницы
```
### 4. Автоматическое перераспределение данных:
#### Скрипт автоматической балансировки
auto_balance.js - запускать по крону каждые 5 минут
```
function autoBalance() {
  // 1. Получить распределение чанков
  const distribution = db.getSiblingDB("config").chunks.aggregate([
    { $group: { _id: "$shard", chunks: { $sum: 1 } } }
  ]).toArray()
  
  const avgChunks = distribution.reduce((s, d) => s + d.chunks, 0) / distribution.length
  const maxChunks = Math.max(...distribution.map(d => d.chunks))
  
  // 2. Если дисбаланс превышает порог
  if (maxChunks > avgChunks * 1.5) {
    const overloadedShard = distribution.find(d => d.chunks === maxChunks)._id
    const underloadedShard = distribution.find(d => d.chunks === Math.min(...distribution.map(d => d.chunks)))._id
    
    // 3. Найти чанки для перемещения
    const chunksToMove = db.getSiblingDB("config").chunks.find({ 
      shard: overloadedShard 
    }).limit(Math.ceil((maxChunks - avgChunks) / 2))
    
    // 4. Переместить чанки
    chunksToMove.forEach(chunk => {
      print(`Moving chunk ${chunk._id} from ${overloadedShard} to ${underloadedShard}`)
      sh.moveChunk(chunk.ns, chunk.min, underloadedShard)
    })
  }
}

autoBalance()
```
#### Настройка алертов в prometheus-alerts.yml
```yaml
groups:
  - name: mongodb_sharding
    rules:
      - alert: HotShardDetected
        expr: mongodb_hot_shard_ratio > 1.5
        for: 5m
        annotations:
          summary: "Горячий шард обнаружен"
          action: "Запустить автоматическую балансировку"
          
      - alert: ChunkSkewHigh
        expr: mongodb_chunk_count_difference > 500
        for: 10m
        annotations:
          summary: "Дисбаланс чанков превышает 500"
          action: "Требуется ручное вмешательство"
```
### 5. Профилактика «горячих» шардов
| Мера | Описание |
|------|----------|
| Правильный выбор шард-ключа | Hashed для равномерного распределения, range для диапазонных запросов |
| Префикс шард-ключа | Добавление префикса к популярному шард-ключу (например, category:electronics → subcategory) |
| Мониторинг трендов | Отслеживание роста популярных категорий в реальном времени |
| Предварительное разбиение | Pre-splitting чанков для популярных коллекций |
| Тестирование нагрузки | Load testing перед распродажами |

Пример предварительного разбиения. 
Для популярной категории electronics - создать 100 чанков заранее
```javascript
for (let i = 0; i < 100; i++) {
  sh.splitAt("shop.products", { category: "electronics" }, { 
    category: "electronics", 
    productId: i * 1000 
  })
}
```

# Для Задания - 9
## Таблица стратегий чтения для коллекций
* Коллекция products (Товары)

| Операция | Primary | Secondary | Допустимая задержка | Обоснование |
|---------|---------|---------|----------------------|----------|
| Поиск по категориям и фильтрация по цене | ❌ | ✅ | 5 секунд | Кэшируемые данные, цена меняется редко, пользователь может подождать |
| Описание товара на странице продукта | ❌ | ✅ | 5 секунд | Статичная информация, не критична точность до миллисекунд |
| Обновление остатков при покупке | ✅ | ❌ | 0 секунд | Актуальность критична для списания товара |
* Коллекция orders (Заказы)

| Операция | Primary | Secondary | Допустимая задержка | Обоснование |
|----------|---------|-----------|---------------------|-------------|
| История заказов конкретного пользователя | ❌ | ✅ | 10 секунд | Пользователь может подождать, не критично для бизнеса |
| Отображение статуса заказа | ✅ | ❌ | 0 секунд | Точность статуса важна для пользователя |
| Быстрое создание заказа | ✅ | ❌ | 0 секунд | ACID важно, списание остатков |
* Коллекция carts (Корзины)

| Операция | Primary | Secondary | Допустимая задержка | Обоснование |
|----------|---------|-----------|---------------------|-------------|
| Получение текущей корзины | ❌ | ✅ | 3 секунды | Не критично для пользователя |
| Добавление/замена товара в корзине | ✅ | ❌ | 0 секунд | Консистентность важна |
| Слияние гостевой корзины в пользовательскую | ✅ | ❌ | 0 секунд | Целостность данных критична |
## Сводная таблица всех операций
| Коллекция | Операция | Primary | Secondary | Допустимая задержка |
|-----------|----------|---------|-----------|---------------------|
| products | Поиск по категориям | ❌ | ✅ | 5 сек |
| products | Описание товара | ❌ | ✅ | 5 сек |
| products | Обновление остатков | ✅ | ❌ | 0 сек |
| orders | История заказов | ❌ | ✅ | 10 сек |
| orders | Статус заказа | ✅ | ❌ | 0 сек |
| orders | Создание заказа | ✅ | ❌ | 0 сек |
| carts | Получение корзины | ❌ | ✅ | 3 сек |
| carts | Добавление товара | ✅ | ❌ | 0 сек |
| carts | Слияние корзин | ✅ | ❌ | 0 сек |
## Конфигурация Read Preference в MongoDB:
### Для чтения с secondary реплик:
* products - поиск по категориям
```javascript
db.products.find({ category: "electronics", price: { $lt: 50000 } })
  .readPref("secondaryPreferred")
```
* orders - история заказов пользователя
```javascript
db.orders.find({ clientId: "CUST-56789" })
  .sort({ createdAt: -1 })
  .readPref("secondaryPreferred")
```
* carts - получение текущей корзины
```javascript
db.carts.findOne({ userId: "CUST-56789", status: "active" })
  .readPref("secondaryPreferred")
```
### Для чтения только с primary:
* products - обновление остатков (в транзакции)
```javascript
session.startTransaction()
db.products.updateOne(
  { productId: "PROD-123", "stock.moscow": { $gt: 0 } },
  { $inc: { "stock.moscow": -1 } },
  { readPreference: "primary" }
)
session.commitTransaction()
```
* orders - создание заказа (в транзакции)
```javascript
session.startTransaction()
db.orders.insertOne(order, { readPreference: "primary" })
db.carts.updateOne(
  { userId: "CUST-56789", status: "active" },
  { $set: { status: "ordered" } },
  { readPreference: "primary" }
)
session.commitTransaction()
```
## Настройка уровней консистентности (Write Concern):
* Критические операции: списание остатков и создание заказа
```javascript
db.products.updateOne(
  { productId: "PROD-123" },
  { $inc: { "stock.moscow": -1 } },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
)
```
* Некритичные операции: история заказов (можно ниже)
```javascript
db.orders.find({ clientId: "CUST-56789" })
  .readPref("secondaryPreferred")
  .readConcern("local")
```
## Обоснование допустимой задержки репликации
| Коллекция | Допустимая задержка | Обоснование |
|-----------|---------------------|-------------|
| products | 5 сек | Товары обновляются нечасто, цена меняется несколько раз в день |
| orders (история) | 10 сек | Пользователь просматривает историю, не требует мгновенной актуальности |
| orders (статус) | 0 сек | Пользователь ждёт подтверждения, важно видеть точный статус |
| carts | 3 сек | Добавление товара и просмотр корзины - последовательные действия |
## Риски при большой задержке репликации
| Ситуация | Риск | Решение |
|----------|------|---------|
| Пользователь добавил товар в корзину, но читает со secondary | Товара может не быть в корзине при просмотре | Использовать primary для операций добавления |
| Товар закончился, но secondary ещё показывает остаток | Пользователь видит неактуальный остаток | Установить writeConcern: "majority" |
| Статус заказа изменился, но secondary отстаёт | Пользователь видит старый статус | Читать статус только с primary |
## Пример полной конфигурации для приложения
Конфигурация подключения к MongoDB
```javascript
const mongoConfig = {
  // По умолчанию - secondaryPreferred для чтения
  readPreference: "secondaryPreferred",
  
  // Для критических операций - переопределение
  collections: {
    products: {
      updates: { readPreference: "primary", writeConcern: "majority" },
      reads: { readPreference: "secondaryPreferred", maxStalenessSeconds: 5 }
    },
    orders: {
      history: { readPreference: "secondaryPreferred", maxStalenessSeconds: 10 },
      status: { readPreference: "primary" },
      writes: { readPreference: "primary", writeConcern: "majority" }
    },
    carts: {
      reads: { readPreference: "secondaryPreferred", maxStalenessSeconds: 3 },
      writes: { readPreference: "primary", writeConcern: "majority" }
    }
  }
}
```

# Для задания - 10
## Определение критических данных для переноса в Cassandra:
### Анализ сущностей
| Сущность | Текущая БД | Cassandra? | Обоснование |
|----------|------------|------------|-------------|
| Заказы (orders) | MongoDB | ✅ Да | Высокая нагрузка на запись (50K запросов/сек), нужна высокая масштабируемость |
| Корзины (carts) | MongoDB | ✅ Да | Временные данные, высокая скорость записи, TTL |
| История заказов | MongoDB | ✅ Да | Аналитические нагрузки, OLAP, большие объёмы |
| Товары (products) | MongoDB | ❌ Нет | Сложные запросы, агрегации, частые обновления остатков |
| Каталог товаров | MongoDB | ❌ Нет | Многообразные фильтры, поиск по атрибутам |
### Почему Cassandra подходит для этих данных
| Критерий | Описание |
|----------|----------|
| Высокая нагрузка на запись | Cassandra оптимизирована для write-heavy нагрузок (50K+ запросов/сек) |
| Leaderless репликация | Нет единой точки отказа, любой узел может принимать запросы |
| Линейное масштабирование | Добавление узлов даёт линейный прирост производительности без перераспределения всех данных |
| Геораспределённость | Поддержка мульти-датацентровой репликации из коробки |
| TTL (время жизни) | Автоматическое удаление старых корзин и заказов |
### Почему MongoDB остаётся для товаров
|Критерий | Описание |
|---------|----------|
| Сложные агрегации | MongoDB имеет богатый pipeline aggregation |
| Гибкая схема | Товары имеют разные атрибуты в зависимости от категории |
| Транзакции | Обновление остатков требует ACID |
## Концептуальная модель данных в Cassandra
### Таблица заказов (orders_by_client)
```sql
CREATE TABLE shop.orders_by_client (
    client_id text,
    order_id text,
    created_at timestamp,
    status text,
    total_amount decimal,
    geo_zone text,
    items list<frozen<order_item>>,
    delivery_address text,
    PRIMARY KEY ((client_id), created_at, order_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 7776000  -- 90 дней
  AND gc_grace_seconds = 86400;
```
Partition Key: `client_id` - равномерное распределение по клиентам
Clustering Keys: `created_at`, `order_id` - сортировка по дате
### Таблица статусов заказов (order_status)
```sql
CREATE TABLE shop.order_status (
    order_id text,
    status text,
    updated_at timestamp,
    PRIMARY KEY (order_id)
) WITH default_time_to_live = 7776000; -- 90 дней
```
Partition Key: `order_id` - точечные запросы по ID заказа
### Таблица корзин по сессии (carts_by_session)
```sql
CREATE TABLE shop.carts_by_session (
    session_id text,
    cart_id text,
    user_id text,
    items list<frozen<cart_item>>,
    status text,
    created_at timestamp,
    expires_at timestamp,
    PRIMARY KEY ((session_id), created_at)
) WITH default_time_to_live = 604800; -- 7 дней
```
Partition Key: `session_id` - поиск по сессии гостя
### Таблица корзин по пользователю (carts_by_user)
```sql
CREATE TABLE shop.carts_by_user (
    user_id text,
    cart_id text,
    session_id text,
    items list<frozen<cart_item>>,
    status text,
    updated_at timestamp,
    PRIMARY KEY ((user_id), updated_at)
) WITH CLUSTERING ORDER BY (updated_at DESC)
  AND default_time_to_live = 604800; -- 7 дней
```
Partition Key: `user_id` - поиск по пользователю
### UDT (User Defined Types)
```sql
CREATE TYPE shop.order_item (
    product_id text,
    name text,
    quantity int,
    price decimal,
    category text
);

CREATE TYPE shop.cart_item (
    product_id text,
    quantity int,
    price decimal,
    added_at timestamp
);
```
### Обоснование выбора partition key
| Таблица | Partition Key | Почему? | Равномерность | Риски |
|---------|---------------|---------|---------------|-------|
| orders_by_client | client_id | Запросы всегда по клиенту | ✅ Высокая, много клиентов | Partition может разрастись |
| order_status | order_id | Точечные запросы | ✅ Уникальные ID | Нет |
| carts_by_session | session_id | Гостевые корзины | ✅ Много сессий | Нет |
| carts_by_user | user_id | Авторизованные пользователи | ✅ Много пользователей | Активные пользователи создают нагрузку | 
## Стратегии целостности данных
### Три стратегии Cassandra
| Стратегия | Описание | Latency | Консистентность |
|-----------|----------|---------|-----------------|
| Hinted Handoff | Временное хранение записи при недоступности узла | Низкая | Слабая (eventual) |
| Read Repair | Проверка и исправление при чтении | Средняя | Сильная (при чтении) |
| Anti-Entropy Repair | Периодическая синхронизация Merkle деревьев | Высокая (фоновая) | Полная |
### Выбор стратегий по типам данных
| Таблица | Hinted Handoff | Read Repair | Anti-Entropy | Обоснование |
|---------|----------------|-------------|--------------|-------------|
| orders_by_client | ✅ | ✅ | ✅ | Целостность заказов критична, можно ждать фонового ремонта |
| order_status | ✅ | ✅ | ✅ | Статус важен, но допустима небольшая задержка |
| carts_by_session | ✅ | ❌ | ❌ | Корзины - временные данные, высокая скорость важнее |
| carts_by_user | ✅ | ✅ | ❌ | Активные корзины, нужен баланс |
### Конфигурация для каждой таблицы
```sql
-- orders_by_client: высокая консистентность
CREATE TABLE shop.orders_by_client (...) WITH 
  hinted_handoff_enabled = true,
  read_repair_chance = 0.3,
  dc_local_read_repair_chance = 0.1;

-- order_status: максимальная консистентность
CREATE TABLE shop.order_status (...) WITH 
  hinted_handoff_enabled = true,
  read_repair_chance = 0.5,
  dc_local_read_repair_chance = 0.2;

-- carts_by_session: скорость важнее
CREATE TABLE shop.carts_by_session (...) WITH 
  hinted_handoff_enabled = true,
  read_repair_chance = 0,
  dc_local_read_repair_chance = 0;

-- carts_by_user: баланс
CREATE TABLE shop.carts_by_user (...) WITH 
  hinted_handoff_enabled = true,
  read_repair_chance = 0.1,
  dc_local_read_repair_chance = 0.05;
```
