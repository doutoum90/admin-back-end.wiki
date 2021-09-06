Un petit tutoriel pour montrer l'utilisation de SQS.

## 1- installation de aws
S'assurer d'assurer d'avoir [awscli](https://docs.aws.amazon.com/fr_fr/cli/latest/userguide/cli-chap-install.html) installé avant, sinon suivre cet article

## 2- Création d'un queue ayant un nom test
```bash
$ aws --endpoint-url=http://localhost:4566 sqs create-queue --queue-name tests
```

## 3- Envoyer le message 'Hello world !!! 1' dans la queue créée
```bash
$ aws --endpoint-url=http://localhost:4566 sqs send-message --queue-url http://localhost:4566/000000000000/tests --message-body 'Hello world !!! 1'
```

## 4- Lister tout les queues
```bash
$ aws --endpoint-url=http://localhost:4566 sqs list-queues
```

## 5- Lire les messages dans la queue tests
```bash
$ aws --endpoint-url=http://localhost:4566 sqs receive-message --queue-url http://localhost:4566/000000000000/tests
```

## 6- Supprimer la queue tests
```bash
$ aws --endpoint-url=http://localhost:4566 sqs delete-queue --queue-url http://localhost:4566/000000000000/tests
```