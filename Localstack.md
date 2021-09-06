
Cloud local simulant le fonctionnement d'un cloud AWS permettant de tester/développer sans connexion extérieur requise. 

## Installation

- Récupérer un projet depuis un repo Gitlab → en plus de LocalStack le repo émule également un Zookeeper/Kafka local ainsi que MongoDB. 
- Installer Docker & docker-compose.
- Se placer sur le projet voulu (PDI / SFCC-Facade / Get-Media) et lancer les applications voulues → docker-compose up <application>

Par exemple, pour tester kafka-to-pim on a besoin de LocalStack et Kafka → docker-compose up localstack kafka

## Utilisation
### Envoyer un message sur la Queue SQS

Installer [awscli](https://docs.aws.amazon.com/fr_fr/cli/latest/userguide/install-cliv2-linux.html)

Utiliser la commande suivante pour envoyer un message :
```bash
aws --endpoint-url=http://localhost:4566 sqs send-message --queue-url http://localhost:4566/000000000000/dam --message-body '<sqsMockMessageFormatted.json>' 
```
Avec sqsMockMessageFormatted.json un json mock au format attendu par le DAM (copier/coller dans la commande)

Pour être accepté par le DAM la valeur de Message doit être un string. Pour formater rapidement j'ai utilisé ce convertisseur en ligne.
```json
{
    "Message": "some message here",
    "Subject": "asset_bank.media.create"
}
```



