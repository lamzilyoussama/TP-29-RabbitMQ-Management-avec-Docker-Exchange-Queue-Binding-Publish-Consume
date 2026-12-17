# TP 29 - RabbitMQ Management avec Docker

Ce TP montre comment lancer RabbitMQ avec son interface de management, créer un exchange et une queue, les relier, puis publier et consommer un message.


![Téléchargement et démarrage de l'image RabbitMQ](docs/images/01-docker-run.png)


![Conteneur rabbit-server dans Docker Desktop](docs/images/02-docker-container.png)


![Liste des exchanges RabbitMQ](docs/images/03-exchanges.png)


![Détails de 2iteExchange](docs/images/04-exchange-details.png)


![Queue 2iteQueue dans RabbitMQ Management](docs/images/05-queue-create.png)


![Binding de 2iteExchange vers 2iteQueue](docs/images/06-binding.png)


![Publication réussie d'un message depuis l'exchange](docs/images/07-publish.png)


![Message disponible dans 2iteQueue](docs/images/08-queue-message.png)


![Message récupéré depuis 2iteQueue](docs/images/09-consume.png)

## Arrêter et supprimer le conteneur

```powershell
docker stop rabbit-server
docker rm rabbit-server
```
