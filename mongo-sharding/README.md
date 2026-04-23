# MongoDB Sharding - только шардирование (без репликации)

## Запуск

```bash
cd mongo-sharding
docker compose up -d
```
Инициализация
1. Config Server Replica Set
```bash
docker compose exec -T configsvr mongosh --port 27019 --quiet <<EOF
rs.initiate({
  _id: "configReplSet",
  configsvr: true,
  members: [{ _id: 0, host: "configsvr:27019" }]
})
EOF
```
2. Shard 1 Replica Set
```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1ReplSet",
  members: [{ _id: 0, host: "shard1:27018" }]
})
EOF
```
3. Shard 2 Replica Set
```bash
docker compose exec -T shard2 mongosh --port 27020 --quiet <<EOF
rs.initiate({
  _id: "shard2ReplSet",
  members: [{ _id: 0, host: "shard2:27020" }]
})
EOF
```
4. Добавляем шарды и наполняем БД
```bash
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1ReplSet/shard1:27018")
sh.addShard("shard2ReplSet/shard2:27020")

use somedb
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })

// Вставляем 1000 документов
for (let i = 0; i < 1000; i++) {
  db.helloDoc.insertOne({
    name: "Document " + i,
    value: Math.random(),
    createdAt: new Date()
  })
}
EOF
```
Проверка
Общее количество документов
```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```
Количество документов на Shard 1
```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```
Количество документов на Shard 2
```bash
docker compose exec -T shard2 mongosh --port 27020 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```
Статус шардирования
```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb'); sh.status()"
```
