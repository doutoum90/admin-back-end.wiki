Un petit tutoriel pour montrer l'utilisation de SQS.

- S'assurer d'assurer d'avoir awscli installé avant, sinon suivre cet article

- Création d'un queue ayant un nom test
```bash
$ aws --endpoint-url=http://localhost:4566 sqs create-queue --queue-name tests
```

- Envoyer le message 'Hello world !!! 1' dans la queue créée
```bash
$ aws --endpoint-url=http://localhost:4566 sqs send-message --queue-url http://localhost:4566/000000000000/tests --message-body 'Hello world !!! 1'
```

- Lister tout les queues
```bash
$ aws --endpoint-url=http://localhost:4566 sqs list-queues
```

- Lire les messages dans la queue tests
```bash
$ aws --endpoint-url=http://localhost:4566 sqs receive-message --queue-url http://localhost:4566/000000000000/tests
```
- Supprimer la queue tests
```bash
$ aws --endpoint-url=http://localhost:4566 sqs delete-queue --queue-url http://localhost:4566/000000000000/tests
```