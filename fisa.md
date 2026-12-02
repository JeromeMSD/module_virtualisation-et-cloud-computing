[![uB](https://upload.wikimedia.org/wikipedia/fr/c/cc/Logo_EPE_Universit%C3%A9_Bourgogne_Europe.svg)](https://u-bourgogne.fr/) | Polytech Dijon - 4A - FISA <br/> Cloud computing <br/><br/> **[ EXAMEN PRATIQUE ]** | [![ESIREM](https://polytech.ube.fr/wp-content/uploads/2023/02/Logo_Reseau_Polytech.svg_-300x191.png)](https://esirem.u-bourgogne.fr/)
:--- | :---: | ---:
|| À rendre au plus tard le `30 Janvier 2027 à 23h59` ||

Sommaire
---

* [Sujet du projet](#sujet-du-projet)
* [Exigences projet](#exigences-pour-le-projet)

---

Le projet noté du module de Cloud computing évaluera compétences et bonnes pratiques de développement vues en cours. La notation tiendra compte des fonctionnalités déployées dans l’API, de la bonne mise en place des points d’exigences projets, de votre compréhension de votre code ainsi que de la collaboration entre les membres du groupe.

---

# Sujet du projet

[![Twitter](https://f.hellowork.com/blogdumoderateur/2023/07/X-Twitter-Logo-origine.jpg)](https://x.com)

<br/>

Au cours de ce projet, nous allons concevoir et développer les différents microservices d’un nouveau réseau social en mode SaaS, inspiré de **X (anciennement Twitter)** ☝️

L’objectif est de proposer une première version intégrant les fonctionnalités essentielles, comme la publication de messages et les interactions entre utilisateurs ainsi que l’architecture pour porter cette solution. Une architecture à la fois pensée pour déployer l'application au format d'un PoC mais aussi pour anticiper l’ajout de fonctionnalités plus complexes, telles que le stockage et le partage d’images par exemple.

## Déroulé du projet

### Faire place net

Vous allez utiliser le dépôt de TD. ( vous pouvez le renommer si besoin )
1. Déplacez votre travail de TD ( fichiers, dossiers et README.md ) dans un dossier du même nom à la racine du dépôt.
2. Créez un nouveau README.md à la racine du projet qui servira de rapport pour le projet.
    > Vous viendrez l’agrémenter avec le déroulé du projet, les technologies utilisées, des partis pris, difficultés rencontrées & spécificités de votre réseau social.

3. Vous organiserez votre dépôt GitHub avec trois dossiers à la racine du projet à côté du README principal:
    * un pour les fondations Terraform de l'infrastructure physique de l'application (`foundation`).
    * un pour l'environment `kubernetes` qui va déployé votre application.
    * un pour l'`application` content des dossiers le `frontend` & `backend`.


## C'est parti ! 🚀 À partir d'ici, chaque section peut être réalisée indépendement.

---
## Fondation

[![terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform/docs)
[![scaleway](https://img.shields.io/badge/scaleway-663399?style=for-the-badge&logo=scaleway&logoColor=white)](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs)

Qui dit "projet" dit aussi "contraintes supplémentaires" ! Nous voulons une calculatrice qui soit hébergée en France **et** par un fournisseur français. 🐓

```hcl
terraform {
  required_providers {
    scaleway = {
      source = "scaleway/scaleway"
    }
  }
  required_version = ">= 0.13"
}
```

En utilisant le provider Terraform de [Scaleway](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs), fournisseur de Cloud français, décrivez l'infrastructure as code:

* Un **registre** de conteneur.
* Un cluster **Kubernetes**.
* Une base de données de `development` et de `production`.
* Un bucket S3 de `development` et de `production` pour le stockage et le partage d'image.
* Une **entrée DNS** pour `<nom-de-votre-application>.polytech-dijon.kiowy.net` pour résoudre l'IP d'un des **LoadBalancers**.
* Une **entrée DNS** pour `<nom-de-votre-application>-dev.polytech-dijon.kiowy.net` pour résoudre l'IP d'une des **LoadBalancers**.
* Un **LoadBalancer** de `development` et un **LoadBalancer** de `production`.

> Stocker les fichiers dans le dossier `foundation`

```mermaid
graph LR
  subgraph k8s ["Cluster Kubernetes"]
    direction TB
    node1
    node2
    node3
  end
  lbA["LoadBalancer
        (production)"] --> k8s
  lbB["LoadBalancer
        (development)"]  --> k8s
  dns1(["DNS
        calculatrice-dev.polytech-dijon.kiowy.net"]) --> lbB
  dns2(["DNS
        calculatrice.polytech-dijon.kiowy.net"]) --> lbA
  k8s --> db["Base de données
              (production)"]
  k8s --> reg[registre de conteneur]
  k8s --> db2["Base de données
              (develop)"]
  k8s --> s3["Bucket
              (develop)"]
  k8s --> s3["Bucket
              (production)"]
```

**Vous devez utiliser des variables** pour nommer les ressources dédiées à un environment selon les environments (*ex: for_each*).

Cette section est terminée si les commandes `terraform fmt`, `terraform validate` et `terraform plan` s'exécutent sans erreur dans le dossier `foundation`.

> [!tip]
> L'API Terraform de Scaleway ne nécéssite pas d'authentification pour réaliser les commandes `terraform fmt`, `terraform validate` et `terraform plan`. Vous pouvez donc réaliser des commandes sans être connecté. **Vous n'avez pas besoin de vous créer un compte chez Scaleway pour réaliser cette section.**

> [!important]
> Les fichiers ne contiendrons qu'une instance de chaque type de ressource
> (une pour le registre, une pour le cluster, une pour **les** bases de données, une pour **les** entrées DNS et une pour **les** LoadBalancers).
> 
> Le résultat du `terraform plan` est à ajouter au README.md de ce même dossier.


> [!note]
> [Documentation Terraform](https://developer.hashicorp.com/terraform/docs) **-** [Documentation Scaleway Terraform](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs) **-** [Documentation Scaleway](https://www.scaleway.com/en/docs/)

---

### API 🚀

L'API c'est le cerveau de votre SaaS, une interface programmable qui permet de réaliser des traitements. Les requêtes envoyé à l'API sont traiter et de l'information est retourné pour informer ou répondre à la demande l'utilisateur. Que ce soit via un outil comme `curl` ou caché dans les fonctions javascript d'un `frontend`, l'envoie de requête à l'API permet de commander des traitements pour utiliser ses fonctionnalités.

Concevoir une API simple ( `Python/Flask`, `Node` ou `Rust` ). Elle permettra de répondre aux fonctionnalités suivantes :

* Twetter.
* Afficher tous les tweets.
* Enregistrer les tweets dans Redis.
* Afficher les tweets liés à une personne.
* Retweeter.
* *Facultatif -* Afficher les sujets.
* *Facultatif -* Afficher les tweets liés à un sujet.

Via la déclaration de route `GET` et `POST` vous définirez les fonctions pour répondre aux fonctionnalités si dessus ☝️

#### Gestion des hashtags

Gérer les sujets peut se faire en créant une clé dédiée au sujet dans le dictionnaire des utilisateurs.

*Par exemple* : Vous pouvez utiliser des un préfix pour éviter les conflits de clé. Par exemple, les utilisateurs auront une clé au format `u-username` et les sujets `h-hashtag`.

> [!TIP]
> Pour trier les liens entre sujets, utilisateurs et tweets tout se fera au traitement de la requête.

ℹ️ vous pouvez utilisez un autre format, votre choix est à préciser dans le readme.

#### Gestion des objets

L'envoie et le retour de données dans les requêtes et les reponses `HTTP` peut être simplifié via l'utilisation de structure [`JSON`](https://fr.wikipedia.org/wiki/JavaScript_Object_Notation). Vous pourrez gérer vos traitements et/ou transformation de donnée ou de message dans les routes de votre API.

> [!TIP]
> Avant de mettre en place les bases Redis, vous pouvez utiliser des dictionnaires pour tester vos routes et vos fonctionnalités.

Testez vos routes avec la commande `curl`.

---

### Redis

Pour externaliser le stockage des données et garantir leurs concervations en cas redémarrage de l'API, le tout dans une base rapide et sans contrainte vous utiliserez `redis`.

#### Qu'est ce que Redis ?

`Redis` est une base de donnée clé/valeur qui vous permettra de stocker de la donnée sous forme de dictionnaire.

Vous utiliserez Redis comme serveur de données, lancé dans un conteneur sur votre machine. Accessible une fois lancer via `localhost` sur le port `6379`.

Dans un autre terminal vous pouvez lancer `redis` frontalement via la commande :

```bash
docker run --name myredis --rm -p 6379:6379 redis
```

> Tips : utilisez l'outil `redis-cli` pour accéder à `redis` directement sans script `python`.

Si vous stockiez vos tweets dans une variable dictionnaire vous pouvez maintenant la remplacer par un stockage dans le serveur `redis`.

#### Stocker les tweets via Redis

Vous stockerez les messages dans deux bases Redis.

Une base contenant les tweets.

*exemple :* `key=timestamp, value=’{“author”: “username”, “tweet”: ”message”}’`

Une base contenant les utilisateurs dans laquelle la clé sera le nom d’utilisateur et en valeur la liste des clés de ses tweets.

*exemple :* `key=username, value=[timestamp_1, timestamp_2, timestamp_3]`

L'architecture ci-dessus est un exemple. Vous êtes libre de choisir une autre architecture, mais elle doit fonctionner 😉

---

### Tout est dans le détail 🧐

Il ne manque plus que l’interface utilisateur !

Avec la technologie de votre choix ( `HTML/CSS/JS`, `Node`, `VueJS`, `React`… ) réalisé un `frontend` pour communiquer avec votre API. Via boutons et formulaires, il permettra d’appeler les différentes routes de votre API et de mettre en forme leurs retours.

Laissez libre court à vos envies et votre imagination pour designer votre réseau social, la forme importe peu mais elle devrait **couvrir toutes fonctionnalités de l’API** décrite dans la section [API 🚀](#api-🚀)

ℹ️ N’oubliez pas le **Dockerfile** pour permettre le lancement du frontend dans un conteneur.

> [!tip]
> Pas de nécessité à faire un frontend exceptionnel, seul le fait de pouvoir utiliser les fonctionnalités sera évalué.

> [!NOTE]
> Documentations pour la section:
>  [Documentation Flask](https://flask.palletsprojects.com/en/3.0.x/)
> **-** [Documentation Docker](https://docs.docker.com/)
> **-** [Documentation Redis](https://redis.io/docs/latest/)
> **-** [RAPPEL Docker](/docs/rappel-docker.md)
> **-** [RAPPEL GitHub & Readme](/docs/rappel-github.md)
> **-** [RAPPEL HTTP/S et API](/docs/rappel-http.md)
> **-** [RAPPEL DNS](/docs/rappel-dns.md)

---

# Kubernetes

[![k8s](https://img.shields.io/badge/kubernetes-326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/docs/home/)

Utilisez Kubernetes pour déployer votre application au sein d'un namespace à votre nom.

1. Pour chaque *microservice*, déclarez un [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) et un [Service](https://kubernetes.io/fr/docs/concepts/services-networking/service/) pour exposer le conteneur de ce dernier.
2. Passer en variable environnement les variables permettant la connexion entre les services qui doivent l'être.
3. Veillez à avoir dans vos [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) les paramêtres suivants au niveau du conteneur.
    ```yaml
    # ...
    resources:
      requests:
        cpu: "4m"
        memory: "32Mi"
    ```
4. Exposer le service frontend et le backend via une règle [HTTPRoute](https://kubernetes.io/fr/docs/concepts/services-networking/gateway/#api-kind-httproute) pour le nom de domaine défini dans la section [Fondation](#fondation).

Une fois la configuration déployée, accéder à votre nom de domaine via un navigateur doit vous permettre d'utiliser twitter.

```mermaid
 graph LR
    subgraph "Kubernetes"
    subgraph "Votre Namespace"
    subgraph "front-replicaset"
      pod-front
    end
    subgraph "api-replicaset"
      pod-api
    end
    subgraph "redis-replicaset"
      pod-redis[("Redis
                  pod")]
    end
    svc-api([svc-api]) --> pod-api
    svc-redis([svc-redis]) --> pod-redis
    pod-api -.-> svc-redis
    ing -->|"${VOTRE_URL}/api"| svc-api
    ing(HTTPRoute) -->|"${VOTRE_URL}/"| svc-front
    svc-front([svc-front]) --> pod-front
    end
    end
```

**Les liens en pointillés ne sont pas à décrire de façon explicite dans la configuration Kubernetes, mais seront à coder dans les applications.**

Cette section est terminée si vous accédez à votre application en utilisant l'URL `<nom-de-votre-application>.polytech-dijon.kiowy.net` dans votre navigateur.

> [!important]
> Il n'y a pas de DNS configuré pour cet environment, utilisez votre DNS local pour que `<nom-de-votre-application>.polytech-dijon.kiowy.net` resolve l'adresse IP obtenue par la commande `kubectl get gateway -A`.
> `/etc/hosts` (linux) ou `C:/Windows/system32/drivers/etc/hosts` (windows)
> ```
> # ...
> <IP-de-la-gateway>   <nom-de-votre-application>.polytech-dijon.kiowy.net
> ```

> [!NOTE]
> Documentations pour la section:
> [Kubernetes](https://kubernetes.io/docs/home/)
> **-** [K8S Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
> **-**  [K8S Service](https://kubernetes.io/fr/docs/concepts/services-networking/service/)
> **-**  [K8S ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
> **-**  [K8S Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
> **-**  [K8S Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
> **-** [K8S Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
> **-**  [kubectl Cheat Sheet](https://kubernetes.io/fr/docs/reference/kubectl/cheatsheet/)

---

## Exigences pour le projet

Ce projet à rendre au plus tard le `30 Janvier 2027 à 23h59`.

> [!WARNING]
> À partir de cette date, aucune modification du dépôt ou de code ne sera prise en compte.

### GitHub

Vous rendrez votre code via un dépôt GitHub, auquel vous m’aurez ajouté en tant que collaborateur.

* Le dépôt devra être documenté de 4 READMEs :
  * un pour les fondations du projet: contenant le résultat de la commande `terraform plan` ainsi qu'un schema de l'infrastructure qui va être déployé par Terraform.
  * un pour la configuration Kubernetes: contenant les spécificités de votre implémentation et le résultat de la commande suivant au sein de votre namespace:
    ```shell
    kubectl get httproute,deploy,pod,svc,cm,secret,rs
    ```
  * un pour l'application microservice: contenant les informations sur l'application (répartition des fonctionnalités, schéma de données, interconnection). 
  * un global à la racine du dépôt: contenant **au minimum** votre nom, des détails sur le **déroulé du projet** et ce qui a été implémenté ainsi que des **schémas de votre infrastructure et architecture globale**.

> [!important]
> Vos READMEs jouent le rôle de **rapport de projet**, ajoutez y toutes les informations possibles sur celui-ci (détails d'implémentation, difficultés rencontrées, point à amélioré (application, infrastructure) & schémas additionnel).

## Fondation

* Les fichiers `.tf` permettant la déclaration des éléments de fondations doivent être valides syntaxiquement.
* Le `README.md` du dossier `foundation` doit contenir un schema descriptif des fondations avec les noms de vos ressources.
* Le `README.md` du dossier `foundation` doit contenir le résultat de la commande `terraform plan`.

## Kubernetes

* Le dossier `kubernetes` doit contenir les manifestes `.yaml` permettant la déclaration de la configuration de votre environnement.
* Vos manifestes doivent être déployés sans erreur sur le cluster de rendu.
* Un schema descriptif des configuration doit être présent dans le `README.md` du dossier `kubernetes`.

### Docker

* Un Dockerfile pour construire l'API (`backend`).
* Un Dockerfile pour construire le `frontend` si vous utilisez `Node`, `React` ou `VueJs`.
> [!tip]
> Si vous utilisez du `HTML/CSS/JS` utilisez un Dockerfile `nginx`.
* *Bonus -* un fichier `docker-compose.yaml` pour lancer l'ensemble de ces conteneurs localement.

### Redis

* Décrire la structure de donnée utilisée dans le **README**.
* Créez un script `python` pour charger dans la base de donnée `redis` des tweets et des utilisateurs par défaut. Ce script permettra d'avoir une base pour tester l'interface utilisateur.

> [!tip]
> Pour plus de simplicité, je vous recommande de séparer le projet en trois dossiers `foundation`, `kubernetes`, `application`
