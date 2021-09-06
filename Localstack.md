
Cloud local simulant le fonctionnement d'un cloud AWS permettant de tester/développer sans connexion extérieur requise. 

## 1- Création du fichier `docker-compose.yaml`
Créer un fichier `docker-compose.yaml` content le code ci-dessous
```yaml
version: "3.5"

services:
  zookeeper:
    image: bitnami/zookeeper:3.6.3
    container_name: zookeeper_pdi
    ports:
      - 2181:2181
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes

  kafka:
    image: bitnami/kafka:2.8.0
    container_name: kafka_pdi
    ports:
      - 9092:9092
    depends_on:
      - zookeeper
    environment:
      - KAFKA_BROKER_ID=1
      - KAFKA_PORT=9092
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://127.0.0.1:9092
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE=true
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - ./kafka:/kafka

  localstack:
    image: localstack/localstack:0.12.12
    container_name: localstack_pdi
    ports:
      - 4566:4566
      - 4571:4571
    environment:
      - SERVICES=sqs,s3
      - DEFAULT_REGION=eu-west-1
      - DEBUG=1
    volumes:
      - "./.localstack:/tmp/localstack"
      - ./aws:/docker-entrypoint-initaws.d
      - "/var/run/docker.sock:/var/run/docker.sock"

networks:
  default:
    name: pdi

```
## 2- Installation de docker
S'assurer que docker avec `docker version` soit installé sinon s'inspirer de cet [article](https://docs.docker.com/engine/install/)
## 3- Installation de docker-compose
S'assurer que docker-compose `docker-compose version` soient installés sinon  s'inspirer de cet [article](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04-fr).
## 4- démarrage des containers
démarrer les containers avec cette commande

```bash
$ docker-compose up
```
Une fois le demarrage terminé, nous aurons les containers suivants:
   1. Zookeeper
   2. Kafka
   3. localstack

## 5- Vérification des containers
S'assurer que les trois containers soit démarrés avec cette commande
```bash
$ docker ps
````

