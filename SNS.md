## 1- Lister les topics
```bash
$ aws --endpoint-url=http://localhost:4566 sns list-topics
```

## 2- Créer des topics
```bash
$ aws --endpoint-url=http://localhost:4566 sns create-topic --name topic-name
```

## 3- Souscrire au topic 'topic-name'
```bash
$ aws --endpoint-url=http://localhost:4566 sns subscribe --topic-arn arn:aws:sns:eu-west-1:000000000000:topic-name --protocol email --notification-endpoint address.mail@heb.com
```

## 4- Lister les souscriptions
```bash
$ aws --endpoint-url=http://localhost:4566 sns list-subscriptions
```

## 5- Envoyer un message dans le topic
```bash
$ aws --endpoint-url=http://localhost:4566 sns publish  --topic-arn arn:aws:sns:eu-west-1:000000000000:topic-name --message 'Test Message!'
```