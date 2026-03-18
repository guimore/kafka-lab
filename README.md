# Kafka Lab - Docker + Rancher

Laboratorio de Apache Kafka desplegado en contenedores Docker y gestionado con Rancher.

## Stack
- Apache Kafka (KRaft mode - sin Zookeeper)
- Docker
- Rancher
- Kali Linux (VM)

## Arquitectura
git push → GitHub → Jenkins → Docker → Kafka

## Levantar el entorno
```bash
docker-compose -f docker-compose-kafka.yml up -d
```

## Crear un topic
```bash
docker exec -it kafka kafka-topics \
  --create \
  --topic mi-primer-topic \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1
```

## Productor (Terminal 1)
```bash
docker exec -it kafka kafka-console-producer \
  --topic mi-primer-topic \
  --bootstrap-server localhost:9092
```

## Consumidor (Terminal 2)
```bash
docker exec -it kafka kafka-console-consumer \
  --topic mi-primer-topic \
  --bootstrap-server localhost:9092 \
  --from-beginning
```
