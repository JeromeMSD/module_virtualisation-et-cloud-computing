[![uB](https://upload.wikimedia.org/wikipedia/fr/c/cc/Logo_EPE_Universit%C3%A9_Bourgogne_Europe.svg)](https://u-bourgogne.fr/) | Polytech Dijon - 4A  <br/> Cloud computing <br/><br/> **[ EXAMEN PRATIQUE ]** | [![ESIREM](https://polytech.ube.fr/wp-content/uploads/2023/02/Logo_Reseau_Polytech.svg_-300x191.png)](https://esirem.u-bourgogne.fr/)
:--- | :---: | ---:
|| **À rendre au plus tard le `31 Janvier 2027 à 23h59`** ||

---

Le projet noté du module de Virtualisation & Cloud computing évaluera compétences et bonnes pratiques de développement vues en cours. La notation tiendra compte de l'infrastructure déployée, des fonctionnalités déployées dans l'application, de la bonne mise en place des points d’exigences projets, de votre compréhension de votre code ainsi que de la collaboration entre les membres du groupe.

---


Sommaire
---

* [Sujet du projet](#sujet-du-projet)
* [Environnement](#environnement-logiciel)
* [Application](#application)
* [Exigences projet](/docs/exigences-projet.md)
* [Autres documentations](/docs)

---

# Sujet du projet

Vous allez réaliser un **gestionnaire d'IoTs** de la déclaration des ressources Kubernetes, à l'implémentation des composants logiciels de l'application tout en passant par la configuration de l'environnement.

L'objectif de ce projet est de développer une application de supervision de capteurs IoT reposant sur une architecture de microservices événementielle (Event-Driven). L'application permettra de simuler la collecte de mesures de température, d'humidité et de qualité de l'air, de les analyser, de les historiser et de les visualiser à travers un tableau de bord web.

> [!note]
> Le projet se réalise en binôme ou en monôme.

## Déroulé du projet

Ce projet va se dérouler comme la mise sur le marché d'une application.

À l'image de l'équipe tech d'une startup, vous allez deployer une application pour la mettre à disposition d'utilisateurs.
Vous passerez donc par la conception de l'application à la déclaration des fichiers de déploiement Kubernetes pour preparer un déploiement au plus grand nombre dans une infrastructure moderne.

Pour marcher sur les traces du Cloud Natif, nous allons mettre en place de bonnes pratiques dès le départ :

* L'architecture de l'application sera en **Microservices** et ces derniers seront conteneurisés.
* L'application se basera sur le principe des architectures pilotées par les évènements (Event Driven Architecture).
* **La configuration et l'architecture de déploiment** sera faite via `Kubernetes`.

Votre **Event Manager IoT (EMIoT)** sera architecturé comme suit:

```mermaid 
flowchart LR
    user((👤)) -->  UI["Dashboard Web"]
    SIM["Simulateur IoT"] -->|"POST /api/events"| API
    UI -->|"GET /api/measurements"| API

    API -->|"Publie sensor.raw"| rabbitMQ([RabbitMQ])
    API --> DB([PostgreSQL])
    TRI["Microservice de Triage"] --> |"Comsomme sensor_raw.*"| rabbitMQ

    TRI -->|"Publie dans les topics 
              - temperature.*
              - humidity.* 
              - air_quality.*"| rabbitMQ

    T["Service Temperature"] --> |"Comsomme temperature.*"| rabbitMQ
    H["Service Humidité"] --> |"Comsomme humidity.*"| rabbitMQ
    A["Service Qualité de l air"] --> |"Comsomme air_quality.*"| rabbitMQ

    T --> DB[("MongoDB")]
    H --> DB
    A --> DB
```

### Faire place nette


Vous allez utiliser le dépôt de TD. ( vous pouvez le renommer si besoin )
1. Déplacez votre travail de TD ( fichiers, dossiers et README.md ) dans un dossier du même nom à la racine du dépôt. Ajouter également les fichiers de TD de votre binôme dans ce dossier.
2. Créez un nouveau README.md à la racine du projet qui servira de rapport pour le projet (pour l’instant vous pouvez y saisir les membres du groupe).
    > Vous viendrez l’agrémenter avec le déroulé du projet, les technologies utilisées, des partis pris, difficultés rencontrées & spécificités de votre réseau social.

3. Vous organiserez votre dépôt GitHub avec deux dossiers à la racine du projet à côté du README principal:
    * un pour l'environment `kubernetes` qui va déployé votre application.
    * un pour l'`application` content des dossiers pour les différents microservices.
    > Les dossiers `kubernetes` et `application` contiendra un `README.md` dédié.

> [!important]
> Le fichier `application/README.md` contiendra également les commandes nécéssaires pour contruire les images de conteneur du projet ainsi que celles pour en pousser une version dans **Google Artifact Registry**.

4. Dans le cluster Kubernetes, supprimez le namespace que vous aviez créer en TD et créer en un nouveau au format `nombinôme1-nombinôme2` et configurer le en namespace par défault (cf. [Intro du TD Kubernetes](./tds/4_kubernetes.md))

## C'est parti ! 🚀 À partir d'ici, chaque section peut être réalisée indépendement.

---

## Environnement logiciel

[![k8s](https://img.shields.io/badge/kubernetes-326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/docs/home/)

Utilisez Kubernetes pour déployer votre application au sein d'un namespace `nombinome1-nombinome2`.

1. Pour chaque *microservice*, déclarez un [Deploiement](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) (et un [Service](https://kubernetes.io/fr/docs/concepts/services-networking/service/) pour exposer le conteneur de ce dernier si nécessaire).
2. Passer en variable environnement les variables permettant la connexion entre les services qui doivent l'être ainsi que les seuil maximum et minimum pour vos valeurs d'évènements.
3. Veillez à avoir dans vos [Deploiement](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) les paramêtres suivants au niveau du conteneur pour assure le bon scheduling de vos microservices.
    ```yaml
    # ...
    resources:
      requests:
        cpu: "4m"
        memory: "32Mi"
    ```
4. Exposer le service frontend et l'API principale via une règle [HttpRoute](https://kubernetes.io/docs/concepts/services-networking/gateway/#api-kind-httproute) pour le FQDN de votre application. (exemple: `emiot-binome1-binome2.polytech-dijon.dev`)

> [!caution]
> **Vous n'avez pas besion de déployer Gateway !** Elle est déjà présente au sein du cluster.
>
> Créer uniquement un objet de `kind: HTTPRoute` pour votre FQDN en utilisant en `parentRef`:
> ```yaml
> spec:
>   parentRefs:
>   - name: default-gateway
>     namespace: gateway
> ```
> Il y a un exemple de `HTTPRoute` à la fin du [TD5 - Kubernetes - Déploiement d'une application](./tds/5_tout_en_un.md)

5. Ajouter un [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) pour executer le simulateur d'évènement toutes les 10 secondes.

Une fois la configuration déployée, accéder à votre nom de domaine via un navigateur doit vous permettre d'accéder au Dashboard de EMIoT.

**Schema récapitulatif**

```mermaid
graph LR
    subgraph "Kubernetes"
    subgraph "Namespace du binôme"

    subgraph "front (Deployment)"
      pod-front
    end
    subgraph "event-simulator (CronJob)"
      pod-event-simulator
    end
    subgraph "api (Deployment)"
      pod-api
    end
    subgraph "triage (Deployment)"
      pod-triage
    end
    subgraph "temperature (Deployment)"
      pod-temperature
    end
    subgraph "humidity (Deployment)"
      pod-humidity
    end
    subgraph "air-quality (Deployment)"
      pod-air-quality
    end
    subgraph "rabbitmq (Deployment)"
      pod-rabbitmq[("RabbitMQ pod")]
    end
    subgraph "mongodb (Deployment)"
      pod-mongodb[("MongoDB pod")]
    end

    svc-front([svc-front]) --> pod-front
    svc-api([svc-api]) --> pod-api
    svc-rabbitmq([svc-rabbitmq]) --> pod-rabbitmq
    svc-mongodb([svc-mongodb]) --> pod-mongodb

    pod-event-simulator -.-> svc-api
    pod-api -.-> svc-rabbitmq
    pod-api -.-> svc-mongodb

    pod-triage -.-> svc-rabbitmq

    pod-temperature -.-> svc-rabbitmq
    pod-temperature -.-> svc-mongodb

    pod-humidity -.-> svc-rabbitmq
    pod-humidity -.-> svc-mongodb

    pod-air-quality -.-> svc-rabbitmq
    pod-air-quality -.-> svc-mongodb

    ing(HTTPRoute) -->|"${VOTRE_URL}/api"| svc-api
    ing -->|"${VOTRE_URL}/"| svc-front

    end
    end
    user((👤)) --> ing
```

**Les liens en pointillés ne sont pas à décrire de façon explicite dans la configuration Kubernetes, mais seront à coder dans les microservices de votre application.**

Cette section est terminée si vous accédez à votre application en utilisant l'URL `<nom-de-votre-application>.polytech-dijon.dev` dans votre navigateur.

> [!NOTE]
> Documentations pour la section:
> [Kubernetes](https://kubernetes.io/docs/home/)
> **-** [K8S Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
> **-**  [K8S Service](https://kubernetes.io/fr/docs/concepts/services-networking/service/)
> **-**  [K8S Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
> **-**  [K8S CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
> **-**  [K8S Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
> **-** [K8S HTTPRoute](https://kubernetes.io/docs/concepts/services-networking/gateway/#api-kind-httproute)
> **-**  [kubectl Cheat Sheet](https://kubernetes.io/fr/docs/reference/kubectl/cheatsheet/)

## Application

Concevoir un ensemble de microservices.

L'application s'articule en 5 microservices communiquant de manière asynchrone grâce à `RabbitMQ` :

- **Service API** : reçoit les mesures envoyées par les capteurs simulés via une API REST, les publie dans RabbitMQ et permet au frontend de consulter les données historisées.
- **Service Triage** : consomme les événements reçus par RabbitMQ, identifie leur type (température, humidité ou qualité de l'air) et les republie vers les files appropriées grâce au routage par topics.
- **Service Temperature** : traite les mesures de température, détecte les valeurs anormales selon des seuils configurables et enregistre les résultats.
- **Service Humidité** : assure les mêmes fonctionnalités pour les mesures d'humidité.
- **Service Qualité de l Air** : analyse les mesures de qualité de l'air, identifie les éventuelles anomalies et historise les données.

Les trois microservices de traitement utilisent des variables d'environnement pour définir leurs seuils de détection d'anomalies. L'ensemble des mesures est conservé dans une base de données `MongoDB`.

Pour permettre de tester l'application, un service "Simulateur d'évènement" permettra de générer automatiquement des mesures. Un frontend web proposera un tableau de bord affichant les dernières valeurs, leur évolution dans le temps et les anomalies détectées.

L'API principale de l'application présente deux endpoints:

* `POST` &nbsp;: Envoyer un évènement pour triage. 
> [!tip]
> exemple d'évènement accepté par l'API
> ```json
> {
>   "sensor_id": "sensor-001",
>   "type": "temperature",
>   "value": 24.5,
>   "unit": "celsius",
>   "timestamp": "2026-12-13T15:30:00Z"
> }
>```
* `GET`  &emsp;: Récupérer les évènements et les alertes pour affichage.

Pour vos tests, vous pouvez stocker les résultats dans une variable dictionnaire.

> [!TIP]
> Bonne pratique : pour plus de clarté, utilisez un préfix pour vos routes api.
> **exemple :**`/api/ma_route` ou `/v1/ma_route` pour le versionning des endpoints.

Utilisez `curl` pour envoyer ou lire les évènements. [Rappel HTTP/S et API](/docs/rappel-http.md)

```bash
# Rappel
curl -X POST/GET -h localhost:PORT -d "event={}"
```

### Historisation des évènements

Et que ce soit par contrainte produit ou *par goût de la chose bien faite* :
on va chercher à stocker les évènements pour pouvoir suivre l'évolution de nos métriques ! (et oui, relever une température, c'est une métrique où le système c'est notre environment)

Utilisons [MongoDB](https://www.mongodb.com/docs/get-started/) comme conteneur externe à l'API pour l'historisation des évènements.

#### MongoDB

MongoDB est un système de gestion de base de données NoSQL qui stocke les informations sous forme de documents proches du format JSON (techniquement en BSON), plutôt que dans des tables relationnelles comme PostgreSQL ou MySQL.

Contrairement aux bases SQL traditionnelles, MongoDB utilise des collections contenant des documents, dont la structure peut être flexible.

#### Mise en place de la connexion Redis dans l'API

Connectons maintenant l’API à une base MongoDB
Documentation 👉 [python et MongoDB](https://www.w3schools.com/python/python_mongodb_getstarted.asp)

```python
import pymongo
myclient = pymongo.MongoClient("mongodb://localhost:27017/")
mydb = myclient["mydatabase"]
```

> [!tip]
> Utilisez `curl` pour tester l'envoie d'évènement des calculs et récupérer le résultat en base via `mongosh`.

### Gérer les évènements

[![LapinMQ](https://img.shields.io/badge/rabbitmq-%23FF6600.svg?&style=for-the-badge&logo=rabbitmq&logoColor=white)](https://rabbitmq.com/)

Via un nouveau conteneur, démarrez [**RabbitMQ**](https://rabbitmq.com/) qui servira de serveur de files d'attente.

```bash
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.12-management
```

> [!tip]
> Si vous n'avez pas eu l'occasion d'essayer lors du TD sur la conteneurisation, tester RabbitMQ avec le tutoriel suivant ! 👉 [ RabbitMQ Hello World ](https://rabbitmq.com/tutorials/tutorial-one-python.html)
>
> **Il y a même un tutoriel sur la gestion de topics pour séparer les évènements [RabbitMQ tutorial - Topics](https://www.rabbitmq.com/tutorials/tutorial-five-python), c'est fou ! 😉**

Comment la file d'attente doit être ajoutée à l'API: chaque fois que l'API reçoit nouvel évènement, elle crée un message JSON possiblement sous le format suivant et l'envoie au topic de `sensor_raw`, qui sert de file d'attente pour tous les évènements.

```json
{
  "sensor_id": "sensor-001",
  "type": "temperature",
  "value": 24.5,
  "unit": "celsius",
  "timestamp": "2026-12-13T15:30:00Z"
}
```

**D'autres programmes sont donc à développer**, ils seront chargés de consommer les messages. Pour chaque message, un des consommateur devra le traité (ajouter l'identifiant de l'évènement, si la valeur est anormale) et le sauvegarder proprement en base.

### Simulateur d'évènement

Implémenter un code python qui génère aléatoirement un évènement au format suivant: 

```json
{
  "sensor_id": "sensor-001",
  "type": "temperature",
  "value": 24.5,
  "unit": "celsius",
  "timestamp": "2026-12-13T15:30:00Z"
}
```

ou `type` peut-être `temperature`, `humidity` ou `air_quality`.

### Implémenter le dashboard (Frontend)

Ça vous dit un peu de design et d’implémentation d’interface ?

**Une seule consigne :**
Créer un frontend qui permet à l’utilisateur de voir l'historique des derniers évènements par catégorie (temperature, humidité, qualité de l'air) ainsi que la liste des valeurs anormales reçues.

### Dockerization

[![docker](https://img.shields.io/badge/DOCKER-blue?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/)

Conteneurisez les microservices `frontend`,`temperature`, `API`, `event_simulator`, `triage`, `temperature`, `humidity` et `air_quality`.

### Exemple de fonctionnement pour envoyer un évènement à EMIoT

```mermaid
graph LR
    S([Simulateur IoT]) -.->|"Génère une mesure et envoi HTTP POST /api/events"| B["Réception et validation"]
    B -->|"{sensor_id, type, value, timestamp}"| Q[("RabbitMQ :
      sensor.raw")]
    B -.->|"HTTP 202 Accepted"| S
    T[Triage Service] -.-> |"Consomme le message"| Q
```

### Exemple de récuperation d'évènement par l'UI

```mermaid
graph LR
    user((👤)) -->|"Consulte le dashboard"| F[Frontend]
    F -->|"HTTP GET /api/measurements"| A[API Service]
    A -->|"find + sort timestamp"| DB[(MongoDB)]
    DB -.->|"Liste des mesures"| A
    A -.->|"HTTP 200 + JSON"| F
    F -.->|"Actualise les graphiques et alertes"| user
```


### Exemple de fonctionnement pour le triage des évènements

```mermaid
graph LR
   T[Triage Service] -.-> |Consomme sensor.raw|Q[("RabbitMQ")]
    T -->|"Publie : temperature.*"| Q
    T -->|"Publie : humidity.*"| Q
    T -->|"Publie : air_quality.*"| Q

    C1[Temperature Service] -.-> |"temperature.*"| Q 
    C2[Humidity Service] -.-> |"humidity.*"| Q 
     C3[Air Quality Service] -.-> |"air_quality.*"| Q 

    C1 -->|"insert_one : température"| DB[(MongoDB)]
    C2 -->|"insert_one : humidité"| DB
    C3 -->|"insert_one : qualité de l'air"| DB
```

> [!NOTE]
> Documentations pour la section:
>  [Documentation Flask](https://flask.palletsprojects.com/en/3.0.x/)
> **-** [Documentation Docker](https://docs.docker.com/)
> **-** [Documentation Redis](https://redis.io/docs/latest/)
> **-** [Documentation RabbitMQ](https://www.rabbitmq.com/docs)
> **-** [RAPPEL Docker](/docs/rappel-docker.md)
> **-** [RAPPEL GitHub & Readme](/docs/rappel-github.md)
> **-** [RAPPEL HTTP/S et API](/docs/rappel-http.md)

---

### [Exigences pour le projet 👈](docs/exigences-projet.md)
