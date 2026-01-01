"# TP 29 - RabbitMQ Management avec Docker + Exchange/Queue/Binding + Publish/Consume

## 📋 Description

Ce projet démontre l'utilisation de RabbitMQ avec Docker, incluant la configuration des exchanges, queues, bindings et la publication/consommation de messages via l'interface de gestion RabbitMQ.

## 🚀 Technologies Utilisées

- **RabbitMQ** - Message broker
- **Docker** - Containerisation
- **RabbitMQ Management UI** - Interface de gestion web

## 📸 Screenshots

### 1. RabbitMQ Exchanges Overview

![RabbitMQ Exchanges](screenshots/exchanges.png)

Cette capture d'écran montre la liste des exchanges configurés dans RabbitMQ :
- **(AMQP default)** - Exchange par défaut de type `direct`
- **2iteExchange** - Exchange de type `direct` avec durabilité activée
- **amq.direct** - Exchange direct système
- **amq.fanout** - Exchange fanout système
- **amq.headers** - Exchange headers système
- **amq.match** - Exchange match système
- **amq.rabbitmq.trace** - Exchange de type `topic` pour le tracing
- **amq.topic** - Exchange topic système

### 2. Exchange Bindings Configuration

![Exchange Bindings](screenshots/exchange-bindings.png)

Cette page affiche les détails de l'exchange **2iteExchange** :
- **Type** : `direct`
- **Features** : `durable: true`
- **Bindings** : Montre la liaison entre l'exchange et la queue `2iteQueue` avec une routing key configurée

### 3. Queue Messages

![Queue Messages](screenshots/queue-messages.png)

Cette capture montre la page de gestion des messages de la queue **2iteQueue** :
- **Get messages** : Interface pour récupérer et consommer les messages
- **Message details** : Affiche un message reçu avec :
  - Exchange : `2iteExchange`
  - Routing key : `-`
  - Redelivered : `-`
  - Properties : `delivery_mode: 2`, `headers:`
  - Payload : `"Hi I'm Halmaoui Abdellah from RabbitMQ WebUI"`

### 4. Queues Overview

![Queues Overview](screenshots/queues.png)

Cette page liste toutes les queues configurées :
- **2iteQueue** - Queue de type `classic` avec :
  - Features : `D` (Durable), `Args` (Arguments configurés)
  - State : `idle` (en attente)
  - Messages : Statistiques des messages ready, unacked, et total

### 5. RabbitMQ Overview Dashboard

![RabbitMQ Overview](screenshots/overview.png)

Le tableau de bord principal de RabbitMQ affichant :
- **Totals** : Statistiques globales
  - Queued messages last minute
  - Message rates last minute
  - Currently idle
  - Global counts
- **Nodes** : Informations sur le nœud RabbitMQ
  - Name : `rabbit@HalmaouiAbdellah`
  - File descriptors : `32/32 available`
  - Socket descriptors : `0/29 available`
  - Erlang processes : `242/262 available`
  - Disk space : `5.02 GB high-watermark`
  - Memory : `98.07 MB / 6.62 GB`
  - Uptime : `1m 30s`
- **Connections** : `0`
- **Channels** : `0`
- **Exchanges** : `7`
- **Queues** : `0`
- **Consumers** : `0`

## 🔧 Configuration

### Docker Compose

Le projet utilise Docker pour déployer RabbitMQ avec l'interface de gestion activée :

```yaml
version: '3.8'
services:
  rabbitmq:
    image: rabbitmq:3.12.9-management
    container_name: rabbitmq
    ports:
      - "5672:5672"    # AMQP port
      - "15672:15672"  # Management UI port
    environment:
      RABBITMQ_DEFAULT_USER: HalmaouiAbdellah
      RABBITMQ_DEFAULT_PASS: HalmaouiAbdellah
```

### Accès à l'interface de gestion

- **URL** : http://localhost:15672
- **Username** : HalmaouiAbdellah
- **Password** : HalmaouiAbdellah

## 📝 Concepts RabbitMQ Démontrés

### Exchanges
Les exchanges reçoivent les messages des producteurs et les routent vers les queues selon des règles de binding.

### Queues
Les queues stockent les messages jusqu'à ce qu'ils soient consommés par les applications.

### Bindings
Les bindings définissent la relation entre un exchange et une queue avec une routing key.

### Messages
Les messages sont publiés vers les exchanges et consommés depuis les queues.

## 🎯 Objectifs du TP

- ✅ Déployer RabbitMQ avec Docker
- ✅ Configurer des exchanges et queues
- ✅ Créer des bindings entre exchanges et queues
- ✅ Publier des messages via l'interface de gestion
- ✅ Consommer des messages
- ✅ Comprendre le flux de messages dans RabbitMQ

## 📚 Ressources

- [RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)
- [RabbitMQ Management Plugin](https://www.rabbitmq.com/management.html)
- [Docker Hub - RabbitMQ](https://hub.docker.com/_/rabbitmq)

---

**Auteur** : Halmaoui Abdellah  
**Date** : 2025-12-20
**GitHub** : [https://github.com/ABDELLAH1234512345](https://github.com/ABDELLAH1234512345)
" 
