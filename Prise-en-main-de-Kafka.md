Une fois le localstack démarré, se positionne d'abord dans le conteneur Kafka et tester quelques fonctionnalités en suivant ce petit tutoriel.

## 1- Positionnement dans le container
Se positionner dans le conteneur kafka et dans le bon dossier (/opt/bitnami/kafka)
```bash
$ exec -it kafka_pdi /bin/sh

$ cd ./opt/bitnami/kafka
```

## 2- Création des topics
Créer 3 topics Kafka ayant des noms test, demo, produit.

Nous utilisons `kafka-topics.sh` dans `/opt/bitnami/kafka/bin`

Lui indiquer clairement
- le moteur zookeeper (s'assurer que le conteneur soit démarré)
- Lui indiquer que le cluster a une seule instance, par défaut il a 3 partitions.
- Le nombre des partitions
- Le nom de topics
```bash
$ ./bin/kafka-topics.sh --create  --zookeeper zookeeper_pdi:2181 --replication-factor 1 --partitions 100 --topic test

$ ./bin/kafka-topics.sh --create  --zookeeper zookeeper_pdi:2181 --replication-factor 1 --partitions 100 --topic demo

$ ./bin/kafka-topics.sh --create  --zookeeper zookeeper_pdi:2181 --replication-factor 1 --partitions 100 --topic produit
```

## 3- Lister tous les topics existants
Lui indiquer clairement
- le moteur zookeeper (s'assurer que le conteneur soit démarré)
```bash
$ ./bin/kafka-topics.sh --list --zookeeper zookeeper_pdi:2181
```

## 4- Montrer plus de détails sur topic test

Lui indiquer clairement
- le nom du topic en question
- l'adresse du serveur hébergeant le kafka
```bash
$ ./bin/kafka-topics.sh --describe --topic test --bootstrap-server localhost:9092
```

## 5- Suppression des topic demo et produit
```bash
$ ./bin/kafka-topics.sh --delete --zookeeper localhost:9092 --topic demo

$ ./bin/kafka-topics.sh --delete --zookeeper localhost:9092 --topic produit
```

## 6- Démarrer la console du producteur (ouvrir un nouveau terminal)

Nous utilisons `kafka-console-producer.sh` dans `/opt/bitnami/kafka/bin`

Lui indiquer clairement
- le nom du topic en question
- l'adresse du serveur hébergeant le kafka
```bash
$ exec -it kafka_pdi /bin/sh
$ cd ./opt/bitnami/kafka
$ ./bin/kafka-console-producer.sh --topic test --bootstrap-server localhost:9092
```

## 7- Démarrer la console du consommateur (ouvrir un nouveau terminal)

Nous utilisons `kafka-console-consumer.sh` dans `/opt/bitnami/kafka/bin`

Lui indiquer clairement
- le nom du topic en question
- l'adresse du serveur hébergeant le kafka
- éventuellement le flag  --from-beginning pour démarrer la consommation les messages du début

```bash
$ exec -it kafka_pdi /bin/sh

$ cd ./opt/bitnami/kafka

# consommation de tout les messages du topic du début
$ ./bin/kafka-console-consumer.sh --topic test --from-beginning --bootstrap-server localhost:9092

# consommation de tout les messages du topic à partir du moment
$ ./bin/kafka-console-consumer.sh --topic test --bootstrap-server localhost:9092
```