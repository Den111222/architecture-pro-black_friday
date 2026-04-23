# MongoDB Sharding + Replication + Redis Cache

## Запуск

```bash
cd sharding-repl-cache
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
docker compose exec -T shard1-1 mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1ReplSet",
  members: [
    { _id: 0, host: "shard1-1:27018" },
    { _id: 1, host: "shard1-2:27021" },
    { _id: 2, host: "shard1-3:27022" }
  ]
})
EOF
```
3. Shard 2 Replica Set
```bash
docker compose exec -T shard2-1 mongosh --port 27020 --quiet <<EOF
rs.initiate({
  _id: "shard2ReplSet",
  members: [
    { _id: 0, host: "shard2-1:27020" },
    { _id: 1, host: "shard2-2:27023" },
    { _id: 2, host: "shard2-3:27024" }
  ]
})
EOF
```
4. Добавляем шарды и наполняем БД
```bash
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1ReplSet/shard1-1:27018")
sh.addShard("shard2ReplSet/shard2-1:27020")

use somedb
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })

for (let i = 0; i < 1000; i++) {
  db.helloDoc.insertOne({
    name: "Document " + i,
    value: Math.random(),
    createdAt: new Date()
  })
}
db.createCollection("users")
for (let i = 0; i < 100; i++) {
  db.users.insertOne({
    userId: i,
    name: "User " + i,
    email: "user" + i + "@example.com",
    age: Math.floor(Math.random() * 50) + 18  // возраст от 18 до 88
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
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```
Количество документов на Shard 2
```bash
docker compose exec -T shard2-1 mongosh --port 27020 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```
Количество реплик в Shard 1
```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
```
Количество реплик в Shard 2
```bash
docker compose exec -T shard2-1 mongosh --port 27020 --quiet --eval "rs.status().members.length"
```
Статус шардирования
```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb'); sh.status()"
```
Тест кеширования (второй запрос должен быть <100ms)
```bash
time curl -s http://localhost:8080/users/users > /dev/null
time curl -s http://localhost:8080/users/users > /dev/null
```