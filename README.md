# TP 29 - RabbitMQ Management avec Docker

Ce TP montre comment lancer RabbitMQ avec son interface de management, créer un exchange et une queue, les relier, puis publier et consommer un message.

## Prérequis

- Docker installé et démarré
- Un navigateur web

## Démarrer RabbitMQ

Lancer RabbitMQ 3.12.9 avec l'interface de management et les ports AMQP et Web :

```powershell
docker run -d --hostname rabbit --name rabbit-server `
  -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```

Vérifier que le conteneur fonctionne :

```powershell
docker ps
```

Ouvrir ensuite l'interface d'administration sur [http://localhost:15672](http://localhost:15672) et se connecter avec les identifiants par défaut `guest` / `guest`.

## Étapes du TP

1. Dans **Exchanges**, créer un exchange nommé `2iteExchange` de type **direct**.
2. Dans **Queues and Streams**, créer une queue nommée `2iteQueue`.
3. Depuis la page de `2iteExchange`, ajouter un binding vers `2iteQueue`.
4. Publier le message `Hi I'm Hammam from RabbitMQ WebUI` depuis l'exchange.
5. Ouvrir `2iteQueue` et récupérer le message avec **Get Message(s)**.

## Captures d'écran

### 1. Lancement de RabbitMQ dans Docker

![Téléchargement et démarrage de l'image RabbitMQ](docs/images/01-docker-run.png)

### 2. Conteneur RabbitMQ démarré

![Conteneur rabbit-server dans Docker Desktop](docs/images/02-docker-container.png)

### 3. Exchange disponible

![Liste des exchanges RabbitMQ](docs/images/03-exchanges.png)

### 4. Détails de l'exchange direct

![Détails de 2iteExchange](docs/images/04-exchange-details.png)

### 5. Création de la queue

![Queue 2iteQueue dans RabbitMQ Management](docs/images/05-queue-create.png)

### 6. Binding entre exchange et queue

![Binding de 2iteExchange vers 2iteQueue](docs/images/06-binding.png)

### 7. Publication du message

![Publication réussie d'un message depuis l'exchange](docs/images/07-publish.png)

### 8. Message en attente dans la queue

![Message disponible dans 2iteQueue](docs/images/08-queue-message.png)

### 9. Consommation du message

![Message récupéré depuis 2iteQueue](docs/images/09-consume.png)

## Arrêter et supprimer le conteneur

```powershell
docker stop rabbit-server
docker rm rabbit-server
```
