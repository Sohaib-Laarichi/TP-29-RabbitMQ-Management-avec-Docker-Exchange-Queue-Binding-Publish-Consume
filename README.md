# TP-29: RabbitMQ (Management) avec Docker

## 📋 Objectif

Mettre en place **RabbitMQ** via Docker (image avec interface de management), puis manipuler l'interface web pour :
- Créer un **Exchange**
- Créer une **Queue**
- Établir un **Binding** entre l'exchange et la queue
- **Publier** un message
- **Consommer** (lire) les messages depuis la queue

---

## 📦 Prérequis

- **Docker** installé sur votre machine
- **Docker Compose** (optionnel mais recommandé)
- Navigateur web pour accéder à l'interface de management

---

## 🚀 Démarrage Rapide

### Option 1 : Avec Docker Run

```bash
docker run -d --name rabbitmq-management \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3-management
```

### Option 2 : Avec Docker Compose

Créer un fichier `docker-compose.yml` :

```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq-management
    ports:
      - "5672:5672"    # Port AMQP
      - "15672:15672"  # Port Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq

volumes:
  rabbitmq_data:
```

Puis lancer :

```bash
docker-compose up -d
```

---

## 🌐 Accès à l'Interface de Management

Une fois le conteneur démarré, accédez à l'interface web :

- **URL** : http://localhost:15672
- **Username** : `guest`
- **Password** : `guest`

---

## 📚 Concepts RabbitMQ

### Exchange

Un **Exchange** reçoit les messages des producteurs et les route vers les queues selon des règles de routage. Il existe plusieurs types d'exchanges :

- **Direct** : Route les messages vers les queues dont la routing key correspond exactement
- **Fanout** : Envoie les messages à toutes les queues liées (broadcast)
- **Topic** : Route selon des patterns de routing keys avec wildcards (`*` et `#`)
- **Headers** : Route selon les attributs des headers du message

### Queue

Une **Queue** stocke les messages jusqu'à ce qu'ils soient consommés par une application. Les queues fonctionnent en mode FIFO (First In, First Out) par défaut.

### Binding

Un **Binding** est une relation entre un exchange et une queue. Il définit comment les messages sont routés de l'exchange vers la queue, souvent à l'aide d'une **routing key**.

### Routing Key

Une **Routing Key** est une clé utilisée par l'exchange pour déterminer comment router un message vers une ou plusieurs queues.

---

## 🎯 Tutorial Pas à Pas

### 1️⃣ Créer un Exchange

1. Dans l'interface de management, allez dans l'onglet **Exchanges**
2. Cliquez sur **Add a new exchange**
3. Remplissez les champs :
   - **Name** : `mon-exchange` (ou le nom de votre choix)
   - **Type** : Sélectionnez le type (par exemple `direct`)
   - **Durability** : `Durable` pour persister après redémarrage
4. Cliquez sur **Add exchange**

![3](https://github.com/user-attachments/assets/50a86506-bbca-441f-8c46-44da073c1f04)

### 2️⃣ Créer une Queue

1. Allez dans l'onglet **Queues and Streams**
2. Cliquez sur **Add a new queue**
3. Remplissez les champs :
   - **Type** : `Classic` ou `Quorum`
   - **Name** : `ma-queue` (ou le nom de votre choix)
   - **Durability** : `Durable` pour persister les messages
4. Cliquez sur **Add queue**

![1](https://github.com/user-attachments/assets/cc821714-f187-461c-8615-e827194a5ea4)

### 3️⃣ Créer un Binding

1. Cliquez sur le nom de votre **queue** (`ma-queue`)
2. Dans la section **Bindings**, trouvez **Add binding to this queue**
3. Remplissez les champs :
   - **From exchange** : `mon-exchange`
   - **Routing key** : `ma-routing-key` (une clé de votre choix)
4. Cliquez sur **Bind**

### 4️⃣ Publier un Message

1. Allez dans l'onglet **Exchanges**
2. Cliquez sur le nom de votre exchange (`mon-exchange`)
3. Dans la section **Publish message**, remplissez :
   - **Routing key** : `ma-routing-key` (la même que dans le binding)
   - **Payload** : Le contenu de votre message (ex: `{"message": "Hello RabbitMQ!"}`)
   - **Properties** : Laissez les valeurs par défaut ou personnalisez
4. Cliquez sur **Publish message**

### 5️⃣ Consommer les Messages

1. Allez dans l'onglet **Queues and Streams**
2. Cliquez sur le nom de votre queue (`ma-queue`)
3. Dans la section **Get messages**, configurez :
   - **Ack Mode** : `Automatic ack` (ou `Nack message requeue true` pour tester)
   - **Messages** : Nombre de messages à récupérer
4. Cliquez sur **Get Message(s)**
5. Les messages s'affichent avec leur payload et leurs propriétés

![2](https://github.com/user-attachments/assets/4dadb477-2109-490e-bdd7-b0031c65bab3)

---

## 🛠️ Commandes Docker Utiles

### Vérifier le statut du conteneur

```bash
docker ps
```

### Voir les logs RabbitMQ

```bash
docker logs rabbitmq-management
```

### Arrêter le conteneur

```bash
docker stop rabbitmq-management
```

### Redémarrer le conteneur

```bash
docker start rabbitmq-management
```

### Supprimer le conteneur

```bash
docker rm -f rabbitmq-management
```

---

## 🔧 Dépannage

### Le port 15672 n'est pas accessible

- Vérifiez que le conteneur est bien démarré : `docker ps`
- Vérifiez que le port n'est pas utilisé par une autre application
- Attendez quelques secondes après le démarrage pour que RabbitMQ initialise l'interface web

### Impossible de se connecter avec guest/guest

- L'utilisateur `guest` ne peut se connecter que depuis `localhost` par défaut
- Si vous accédez depuis une autre machine, créez un nouvel utilisateur avec les permissions nécessaires

### Les messages ne sont pas routés vers la queue

- Vérifiez que le **binding** existe entre l'exchange et la queue
- Vérifiez que la **routing key** utilisée pour publier correspond exactement à celle du binding (pour les exchanges de type `direct`)
- Vérifiez le type d'exchange et ses règles de routage

---

## 📖 Références

- [Documentation officielle RabbitMQ](https://www.rabbitmq.com/documentation.html)
- [RabbitMQ Management Plugin](https://www.rabbitmq.com/management.html)
- [RabbitMQ Docker Hub](https://hub.docker.com/_/rabbitmq)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)

---

## ✅ Conclusion

Vous avez maintenant un environnement RabbitMQ fonctionnel avec :
- ✅ RabbitMQ déployé via Docker avec l'interface de management
- ✅ Création d'exchanges, queues et bindings
- ✅ Publication et consommation de messages via l'interface web

Ce TP vous permet de comprendre les concepts fondamentaux de RabbitMQ et de manipuler les principaux composants via l'interface graphique.
